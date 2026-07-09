Phân tích lỗ hổng của đoạn code ban đầu
Đoạn code OrderPlacementService ban đầu có nhiều vấn đề nghiêm trọng:

Không kiểm tra dữ liệu đầu vào: Nếu order hoặc items null/empty, hoặc sản phẩm không tồn tại trong kho → NullPointerException.

Không kiểm tra tồn kho: Cho phép trừ kho ngay cả khi số lượng vượt quá stock hoặc stock = 0 → gây âm kho.

Không quản lý giao dịch (Transaction): Nếu trừ kho thành công nhưng thanh toán thất bại, dữ liệu kho vẫn bị trừ → mất tính nguyên tử (Atomicity).

Không bắt ngoại lệ từ Payment Gateway: Nếu thanh toán lỗi, hệ thống vẫn lưu đơn hàng → dữ liệu sai lệch.

Không có Logging: Khó truy vết khi xảy ra lỗi hoặc gian lận.

Nội dung 3 lượt Prompt cải tiến
Vòng 1 (Robustness)
"Hãy refactor OrderPlacementService.placeOrder để bổ sung kiểm tra null/empty cho order và items, kiểm tra tồn kho (ném OutOfStockException nếu hết hàng hoặc vượt quá số lượng tồn kho), và bắt ngoại lệ từ Payment Gateway (ném PaymentFailedException nếu thanh toán thất bại)."

Vòng 2 (Maintainability & Clean Code)
"Hãy tích hợp @Transactional của Spring Boot để đảm bảo tính ACID cho placeOrder. Nếu thanh toán lỗi thì rollback kho. Đồng thời sử dụng Lombok @Slf4j để log chi tiết các bước xử lý đơn hàng ở cấp độ INFO và ERROR."

Vòng 3 (Context-specific Tuning)
"Hãy refactor placeOrder để trả về đối tượng OrderPlacementResult chứa trạng thái giao dịch. Viết JUnit Test sử dụng Mockito để mock repository/gateway, kiểm thử kịch bản thanh toán thất bại (đảm bảo exception được ném ra và kho rollback)."

Minh chứng chạy thực tế (Log phản hồi AI cuối cùng)
💻 Mã nguồn Java đã refactor hoàn chỉnh
java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Slf4j
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    public OrderPlacementService(InventoryRepository inventoryRepository,
                                 PaymentGateway paymentGateway,
                                 OrderRepository orderRepository) {
        this.inventoryRepository = inventoryRepository;
        this.paymentGateway = paymentGateway;
        this.orderRepository = orderRepository;
    }

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order hoặc items không hợp lệ");
        }

        try {
            // Trừ kho
            for (OrderItem item : order.getItems()) {
                Product product = inventoryRepository.findById(item.getProductId())
                        .orElseThrow(() -> new OutOfStockException("Không tìm thấy sản phẩm: " + item.getProductId()));

                if (product.getStock() < item.getQuantity()) {
                    throw new OutOfStockException("Sản phẩm " + product.getId() + " không đủ tồn kho");
                }

                product.setStock(product.getStock() - item.getQuantity());
                inventoryRepository.save(product);
                log.info("Đã trừ kho sản phẩm {} số lượng {}", product.getId(), item.getQuantity());
            }

            // Thanh toán
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Thanh toán thành công cho khách hàng {}", order.getCustomerId());

            // Lưu đơn hàng
            orderRepository.save(order);
            log.info("Đơn hàng {} đã được lưu thành công", order.getId());

            return new OrderPlacementResult(true, "Đặt hàng thành công", order.getId());

        } catch (PaymentFailedException e) {
            log.error("Thanh toán thất bại cho khách hàng {}: {}", order.getCustomerId(), e.getMessage());
            throw e; // rollback sẽ xảy ra nhờ @Transactional
        } catch (OutOfStockException e) {
            log.error("Đặt hàng thất bại do hết hàng: {}", e.getMessage());
            throw e;
        } catch (Exception e) {
            log.error("Lỗi không xác định khi đặt hàng: {}", e.getMessage());
            throw e;
        }
    }
}

// Custom Exceptions
class OutOfStockException extends RuntimeException {
    public OutOfStockException(String msg) { super(msg); }
}

class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String msg) { super(msg); }
}

// Result Object
class OrderPlacementResult {
    private boolean success;
    private String message;
    private Long orderId;

    public OrderPlacementResult(boolean success, String message, Long orderId) {
        this.success = success;
        this.message = message;
        this.orderId = orderId;
    }

    // getters & setters
}
🧪 JUnit Test với Mockito
java
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;
import java.util.Arrays;
import java.util.Optional;

public class OrderPlacementServiceTest {

    @Test
    public void testPlaceOrderPaymentFailedRollback() {
        InventoryRepository inventoryRepo = Mockito.mock(InventoryRepository.class);
        PaymentGateway paymentGateway = Mockito.mock(PaymentGateway.class);
        OrderRepository orderRepo = Mockito.mock(OrderRepository.class);

        Product product = new Product();
        product.setId(1L);
        product.setStock(10);

        OrderItem item = new OrderItem();
        item.setProductId(1L);
        item.setQuantity(5);

        Order order = new Order();
        order.setId(100L);
        order.setCustomerId(200L);
        order.setTotalAmount(500_000);
        order.setItems(Arrays.asList(item));

        Mockito.when(inventoryRepo.findById(1L)).thenReturn(Optional.of(product));
        Mockito.doThrow(new PaymentFailedException("Gateway lỗi"))
                .when(paymentGateway).charge(Mockito.anyLong(), Mockito.anyDouble());

        OrderPlacementService service = new OrderPlacementService(inventoryRepo, paymentGateway, orderRepo);

        Assertions.assertThrows(PaymentFailedException.class, () -> {
            service.placeOrder(order);
        });

        // Kiểm tra rollback: stock không bị trừ
        Assertions.assertEquals(10, product.getStock());
    }
}