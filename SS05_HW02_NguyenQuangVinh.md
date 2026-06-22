Nội dung prompt đã tối ưu:Context & Role: Bạn là một Kiến trúc sư phần mềm (Software Architect) và Chuyên gia tối ưu hệ thống có nhiều năm kinh nghiệm trong hệ thống Spring Boot lớn. Tôi đang xây dựng một hệ thống gửi thông báo (Notification Service) qua Email và SMS cho khoảng 1 triệu người dùng khi có sự kiện khuyến mãi lớn. Nếu xử lý đồng bộ (Synchronous), hệ thống chắc chắn sẽ bị nghẽn mạch (Timeout) và quá tải.

Task & Requirements: Hãy giúp tôi thiết kế giải pháp xử lý bất đồng bộ (Asynchronous processing) cho bài toán này. Đừng chỉ đưa ra một giải pháp duy nhất, hãy áp dụng các kỹ thuật sau:

Multiple Options: Đề xuất ít nhất 3 phương án kiến trúc khác nhau để giải quyết bài toán này (ví dụ: dùng @Async của Spring, dùng Message Queue như RabbitMQ/Kafka, hoặc công nghệ khác).

Trade-offs: Lập một bảng so sánh chi tiết giữa các phương án dựa trên các tiêu chí: Độ phức tạp khi triển khai, Khả năng chịu tải (Scalability), Tính toàn vẹn dữ liệu (Data persistence/gửi bù nếu lỗi), và Chi phí hạ tầng.

Phân tích giả định (What-if Scenario): Đánh giá rủi ro và cách hệ thống ứng phó trong kịch bản: “Nếu lượng yêu cầu gửi tăng đột biến lên gấp 5 lần (5 triệu request trong thời gian ngắn), phương án nào sẽ sập đầu tiên, phương án nào sẽ đứng vững và tại sao?”

Output Format: > - Phần 1: Phân tích 3 phương án.

Phần 2: Bảng so sánh Trade-offs.

Phần 3: Phân tích kịch bản giả định What-if.

Phần 4: Cung cấp đoạn mã nguồn Java minh họa cấu hình/xử lý cho phương án mà bạn khuyến nghị là tối ưu nhất cho quy mô 1 triệu người dùng.

2. Kết quả phản hồi do AI sinh ra (Bảng so sánh & Mã nguồn Java)Bảng so sánh giải pháp kiến trúc (Trade-offs)Tiêu chí so sánhPhương án 1: Spring Boot @Async (Thread Pool nội bộ)Phương án 2: Sử dụng Message Queue (RabbitMQ / Apache Kafka)Phương án 3: Sử dụng Database làm Queue (Polling/Inbox Pattern)Độ phức tạpRất thấp (Chỉ cần thêm annotation và cấu hình TaskExecutor)Trung bình đến Cao (Cần cài đặt, quản lý và vận hành cụm MQ riêng)Thấp (Tận dụng cơ sở dữ liệu có sẵn)Khả năng chịu tảiKém (Phụ thuộc hoàn toàn vào Memory/RAM của ứng dụng)Rất tốt (Hỗ trợ phân tán, mở rộng theo chiều ngang dễ dàng)Tệ (Dễ gây nghẽn cổ chai - Bottleneck tại Database khi ghi/đọc liên tục)Đảm bảo dữ liệuKhông an toàn (Nếu sập server, các request đang đợi trong RAM sẽ mất sạch)Rất an toàn (Hỗ trợ lưu trữ tin nhắn bền vững - Persistence, cơ chế Ack/Retry)An toàn (Dữ liệu nằm trong DB, nhưng tốn công xử lý trạng thái)Chi phí hạ tầng$0$ (Chạy trực tiếp trên server hiện tại)Tốn chi phí cho Cluster MQ riêng biệtTốn chi phí mở rộng tài nguyên DB nếu tần suất quét caoPhân tích kịch bản giả định (What-if Scenario)Phương án 1 (@Async) sẽ SẬP đầu tiên: Khi tải tăng gấp 5 lần, số lượng task đẩy vào LinkedBlockingQueue nội bộ tăng mạnh, làm tràn bộ nhớ RAM (lỗi OutOfMemoryError) dẫn đến sập toàn bộ ứng dụng Spring Boot.Phương án 3 (DB Queue) sẽ gây NGHẼN HỆ THỐNG: Việc 5 triệu bản ghi bị chèn đồng thời vào DB và các tiến trình worker liên tục SELECT FOR UPDATE để quét dữ liệu sẽ làm Lock bảng, CPU DB chạm ngưỡng $100\%$, kéo theo các dịch vụ khác dùng chung DB bị chết đứng.Phương án 2 (Message Queue) sẽ ĐỨNG VỮNG: MQ đóng vai trò như một "bể chứa giảm áp". 5 triệu request sẽ được đẩy thẳng vào Queue một cách nhanh chóng nhờ tốc độ ghi cực cao của Kafka/RabbitMQ. Các Worker phía sau sẽ tiêu thụ (Consume) một cách từ từ theo đúng năng lực xử lý của nó mà không làm sập hệ thống.Mã nguồn Java minh họa (Khuyến nghị sử dụng RabbitMQ)Dưới đây là cấu hình và logic xử lý gửi tin nhắn bất đồng bộ qua RabbitMQ, đảm bảo hệ thống chịu tải tốt lên tới hàng triệu request mà không bị mất mát dữ liệu:Javapackage com.example.notification.config;

```java
import org.springframework.amqp.core.*;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitMQConfig {

    public static final String NOTIFICATION_QUEUE = "notification.queue";
    public static final String NOTIFICATION_EXCHANGE = "notification.exchange";
    public static final String NOTIFICATION_ROUTING_KEY = "notification.routingKey";

    @Bean
    public Queue notificationQueue() {
        // durable = true: Giúp tin nhắn không bị mất khi RabbitMQ restart
        return QueueBuilder.durable(NOTIFICATION_QUEUE).build();
    }

    @Bean
    public DirectExchange notificationExchange() {
        return new DirectExchange(NOTIFICATION_EXCHANGE);
    }

    @Bean
    public Binding binding(Queue notificationQueue, DirectExchange notificationExchange) {
        return BindingBuilder.bind(notificationQueue).to(notificationExchange).with(NOTIFICATION_ROUTING_KEY);
    }
}
```
```java
package com.example.notification.producer;

import com.example.notification.config.RabbitMQConfig;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
@Slf4j
public class NotificationPublisher {

    private final RabbitTemplate rabbitTemplate;

    /**
     * Đẩy yêu cầu gửi thông báo vào Queue (Mất vài miligiây, không gây block API)
     */
    public void publishNotification(String messagePayload) {
        log.info("Đang đẩy tin nhắn vào Queue: {}", messagePayload);
        rabbitTemplate.convertAndSend(
                RabbitMQConfig.NOTIFICATION_EXCHANGE, 
                RabbitMQConfig.NOTIFICATION_ROUTING_KEY, 
                messagePayload
        );
    }
}
```
```java
package com.example.notification.consumer;

import com.example.notification.config.RabbitMQConfig;
import lombok.extern.slf4j.Slf4j;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Service;

@Service
@Slf4j
public class NotificationConsumer {

    /**
     * Lắng nghe và tiêu thụ tin nhắn từ Queue một cách tuần tự/bất đồng bộ theo năng lực hệ thống
     */
    @RabbitListener(queues = RabbitMQConfig.NOTIFICATION_QUEUE, concurrency = "5-10") 
    // concurrency = "5-10" tự động tạo ra từ 5 đến 10 luồng xử lý song song để tiêu thụ tin nhắn nhanh hơn
    public void consumeNotification(String messagePayload) {
        try {
            log.info("Worker đang xử lý gửi thông báo: {}", messagePayload);
            // Giả lập logic kết nối tới bên thứ 3 để gửi SMS/Email (Mất 1-2 giây)
            Thread.sleep(1000); 
            log.info("Đã gửi thành công thông báo!");
        } catch (Exception e) {
            log.error("Lỗi khi xử lý gửi thông báo: {}", e.getMessage());
            // Cấu hình Spring AMQP tự động xử lý requeue hoặc đẩy vào Dead Letter Queue nếu lỗi
            throw new RuntimeException("Gửi thông báo thất bại, kích hoạt cơ chế retry");
        }
    }
}
```