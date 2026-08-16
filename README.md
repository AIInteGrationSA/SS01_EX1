# Bài 1: Phân tích & Lựa chọn - Cấu hình đa môi trường (Profiles)

## Đáp án tối ưu: Phương án B

Phương án B là phương án tối ưu nhất vì sử dụng đúng cơ chế Spring Profiles để tách cấu hình theo từng môi trường:

```properties
# application-local.properties
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b

# application-cloud.properties
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash

# application.properties
spring.profiles.active=local
```

Khi `spring.profiles.active=local`, Spring Boot sẽ nạp `application.properties` trước, sau đó nạp thêm `application-local.properties`. Vì vậy, ở môi trường local, ứng dụng chỉ nhận cấu hình Ollama và dùng model Qwen chạy local.

Khi triển khai lên staging hoặc production, ta chỉ cần đổi profile sang `cloud`, ví dụ:

```properties
spring.profiles.active=cloud
```

hoặc truyền qua biến môi trường / tham số runtime:

```bash
SPRING_PROFILES_ACTIVE=cloud
```

Lúc này Spring Boot sẽ nạp `application-cloud.properties`, ứng dụng dùng OpenRouter theo chuẩn OpenAI-compatible API và gọi model Gemini. Điểm quan trọng là việc chuyển đổi môi trường chỉ diễn ra ở tầng cấu hình, không cần sửa mã nguồn Java.

## Lý do phương án B tốt nhất

Phương án B có các ưu điểm chính:

1. Tách biệt rõ cấu hình theo môi trường

Mỗi môi trường có một file cấu hình riêng. Local dùng Ollama, cloud dùng OpenRouter. Cách này giúp cấu hình dễ đọc, dễ kiểm soát và tránh trộn lẫn thông tin không liên quan.

2. Đúng cơ chế Spring Profiles

Spring Boot hỗ trợ sẵn quy ước:

```text
application-{profile}.properties
```

Khi một profile được kích hoạt, file tương ứng sẽ được nạp tự động. Đây là cách chuẩn để quản lý cấu hình đa môi trường trong Spring Boot.

3. Không cần sửa mã nguồn Java

Việc chuyển từ local sang cloud chỉ cần đổi profile từ `local` sang `cloud`. Điều này phù hợp với yêu cầu đề bài: thay đổi môi trường thông qua properties, không sửa code.

4. Dễ bảo trì và mở rộng

Nếu sau này có thêm môi trường như `test`, `staging`, `prod`, ta chỉ cần tạo thêm:

```text
application-test.properties
application-staging.properties
application-prod.properties
```

Cấu hình được đóng gói theo đúng môi trường, hạn chế lỗi khi triển khai.

5. Bảo mật tốt hơn

API key OpenRouter được lấy từ biến môi trường:

```properties
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
```

Cách này tốt hơn việc ghi thẳng API key vào file cấu hình, giúp tránh lộ thông tin nhạy cảm khi commit source code.

## Phân tích phương án A

Phương án A:

```properties
# application.properties
spring.profiles.active=local
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

Phương án A không tối ưu vì gộp toàn bộ cấu hình local và cloud vào cùng một file `application.properties`.

Các vấn đề chính:

1. Không tận dụng đúng Spring Profiles

Mặc dù có khai báo:

```properties
spring.profiles.active=local
```

nhưng toàn bộ cấu hình Ollama và OpenAI/OpenRouter vẫn nằm chung trong file mặc định. Như vậy profile `local` không thực sự đóng vai trò tách cấu hình theo môi trường.

2. Nguy cơ conflict bean `ChatModel`

Trong Spring AI, nếu cả cấu hình Ollama và OpenAI cùng xuất hiện, Spring Boot auto-configuration có thể cố gắng tạo nhiều bean liên quan đến `ChatModel`, ví dụ một bean cho Ollama và một bean cho OpenAI.

Điều này có thể gây lỗi khi inject một `ChatModel` duy nhất, vì Spring không biết nên chọn bean nào. Một lỗi thường gặp là có nhiều bean cùng kiểu nhưng không có bean nào được đánh dấu `@Primary`.

3. Dễ gây lỗi khi chạy local

Ở môi trường local, developer chỉ muốn dùng Ollama. Tuy nhiên, vì cấu hình OpenRouter vẫn được nạp, ứng dụng có thể yêu cầu biến môi trường:

```properties
OPENROUTER_API_KEY
```

Nếu biến này chưa được thiết lập, ứng dụng có thể lỗi khi khởi động hoặc khi auto-config cố khởi tạo OpenAI client.

4. Khó bảo trì

Khi tất cả cấu hình nằm chung một file, file `application.properties` sẽ ngày càng phình to nếu có thêm nhiều môi trường. Điều này làm tăng nguy cơ chỉnh nhầm cấu hình production khi đang làm local, hoặc ngược lại.

Vì vậy, phương án A có thể chạy trong một số trường hợp đơn giản, nhưng không phải thiết kế tốt cho hệ thống đa môi trường.

## Phân tích phương án C

Phương án C:

```properties
# application.properties
spring.ai.active-model-type=ollama
spring.ai.ollama.url=http://localhost:11434
spring.ai.openai.url=https://openrouter.ai/api/v1
```

Phương án C là phương án kém nhất vì tự đặt key cấu hình riêng nhưng không đúng với các property chuẩn mà Spring AI sử dụng.

Các lỗi kỹ thuật chính:

1. Sai key cấu hình chuẩn của Spring AI

Spring AI không dùng:

```properties
spring.ai.active-model-type
spring.ai.ollama.url
spring.ai.openai.url
```

Các key đúng phải là dạng:

```properties
spring.ai.ollama.base-url
spring.ai.ollama.chat.options.model
spring.ai.openai.api-key
spring.ai.openai.base-url
spring.ai.openai.chat.options.model
```

Vì vậy, các key trong phương án C sẽ không được Spring AI auto-configuration hiểu và áp dụng đúng.

2. Không phải cơ chế Spring Profiles

Phương án C dùng một biến tự đặt:

```properties
spring.ai.active-model-type=ollama
```

Biến này không tự động làm Spring Boot chuyển giữa Ollama và OpenAI. Nếu muốn dùng biến này, lập trình viên phải viết thêm code Java để đọc giá trị và tự quyết định tạo client/model nào. Điều đó vi phạm yêu cầu đề bài là không sửa mã nguồn Java.

3. Thiếu cấu hình model và API key

Phương án C không cấu hình model cụ thể cho Ollama hoặc OpenRouter. Ngoài ra, phần OpenRouter cũng thiếu:

```properties
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

Do đó, nếu chạy cloud, ứng dụng sẽ không đủ thông tin để gọi Gemini thông qua OpenRouter.

4. Khó bảo trì và không theo chuẩn framework

Việc tự phát minh key cấu hình làm hệ thống phụ thuộc vào logic riêng do lập trình viên viết. Điều này làm giảm khả năng tận dụng auto-configuration của Spring Boot/Spring AI, đồng thời khiến người khác khó hiểu và khó vận hành hơn.

## Kết luận

Phương án B là lựa chọn đúng và tối ưu nhất vì:

- Tách cấu hình theo từng môi trường bằng `application-{profile}.properties`.
- Sử dụng đúng cơ chế Spring Profiles của Spring Boot.
- Giúp chuyển đổi giữa local và cloud chỉ bằng cấu hình.
- Tránh nạp đồng thời cấu hình Ollama và OpenAI/OpenRouter.
- Dễ bảo trì, dễ mở rộng và bảo mật hơn.

Phương án A có vấn đề do gộp nhiều cấu hình vào một file, dễ gây conflict bean `ChatModel` và không tách môi trường rõ ràng. Phương án C sai về mặt kỹ thuật vì dùng các key không chuẩn của Spring AI và không thực sự sử dụng Spring Profiles.
"# SS01_EX1" 
