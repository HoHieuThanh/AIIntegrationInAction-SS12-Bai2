
### Nguyên Nhân Kỹ Thuật

Giao thức **Model Context Protocol (MCP)** khi vận hành qua phương thức `Stdio` sử dụng 2 luồng chuẩn của Hệ điều hành (Standard Streams) cho mục đích giao tiếp:

* **`Standard Input (stdin)`**: MCP Server lắng nghe các câu lệnh JSON-RPC được gửi từ MCP Client (Claude Desktop).
* **`Standard Output (stdout)`**: MCP Server gửi các dữ liệu/phản hồi JSON-RPC về lại MCP Client.

Sự cố xảy ra do **Spring Boot mặc định cấu hình**:

1. In logo ASCII Banner lên `System.out` ngay khi khởi động.
2. Cấu hình Logback appender mặc định (`CONSOLE`) ghi toàn bộ log ứng dụng (`INFO`, `DEBUG`, `WARN`, `ERROR`) ra `System.out`.

Khi Claude Desktop đọc dữ liệu từ `stdout`, nó mong chờ một chuỗi **JSON-RPC hợp lệ** (ví dụ: `{"jsonrpc": "2.0", ...}`). Tuy nhiên, các dòng văn bản thô như ` .   ____          _            __ _ _` hay `2026-08-26 INFO ...` lại xuất hiện chen ngang vào giữa luồng truyền tin. Kết quả là bộ parser JSON của Claude Desktop thất bại ngay lập tức với lỗi `Unexpected token` và đóng kết nối.

---

### Bản Vá Mã Nguồn Java (`LogisticsMcpServerApplication.java`)

Sử dụng `SpringApplicationBuilder` để tắt hẳn chế độ in Spring Banner bằng `Banner.Mode.OFF` trước khi context được khởi tạo.

```java
package com.rikkei.mcp;

import org.springframework.boot.Banner;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.builder.SpringApplicationBuilder;

@SpringBootApplication
public class LogisticsMcpServerApplication {

    public static void main(String[] args) {
        // Tắt hoàn toàn Banner của Spring Boot để tránh ô nhiễm stdout
        new SpringApplicationBuilder(LogisticsMcpServerApplication.class)
                .bannerMode(Banner.Mode.OFF)
                .run(args);
    }
}

```

---

### Bản Vá Cấu Hình Logback (`src/main/resources/logback-spring.xml`)

Tạo file `logback-spring.xml` để cấu hình Appender chỉ định rõ thuộc tính `<target>System.err</target>`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Appender ghi log ra Standard Error (System.err) -->
    <appender name="STDERR" class="ch.qos.logback.core.ConsoleAppender">
        <!-- Chuyển hướng luồng xuất từ System.out mặc định sang System.err -->
        <target>System.err</target>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Tối giản log của các thư viện khung để tránh nhiễu -->
    <logger name="org.springframework" level="INFO" />
    <logger name="com.rikkei.mcp" level="DEBUG" />

    <!-- Root Logger điều hướng toàn bộ log sang STDERR -->
    <root level="INFO">
        <appender-ref ref="STDERR" />
    </root>

</configuration>

```

---

### Cơ Chế Phân Luồng & Lý Do Giải Pháp Hoạt Động

Trong kiến trúc hệ điều hành Unix/Linux/Windows, mỗi tiến trình (Process) khi được khởi tạo mặc định sở hữu **3 File Descriptors độc lập**:

```text
┌─────────────────────────────────────────────────────────────┐
│                     MCP Server Process                      │
│                                                             │
│   [FD 0] Standard Input  (stdin)   ◄─── [JSON-RPC Requests] │
│   [FD 1] Standard Output (stdout)  ───► [JSON-RPC Responses]│
│   [FD 2] Standard Error  (stderr)  ───► [Logs & Debug Info] │
└─────────────────────────────────────────────────────────────┘

```

1. **Phân tách hoàn toàn dữ liệu và log:**
   MCP Client (Claude Desktop) chỉ đăng ký lắng nghe duy nhất `FD 1 (stdout)` để bóc tách thông tin JSON-RPC. Mọi dữ liệu đẩy vào `FD 2 (stderr)` sẽ bị Claude Desktop bỏ qua hoặc ghi nhận riêng vào file log của ứng dụng (`mcp.log` trong Claude App Data).
2. **Duy trì khả năng quan sát (Observability):**
   Việc chuyển log sang `System.err` giúp kỹ sư không bị "mù" thông tin khi ứng dụng xảy ra ngoại lệ. Toàn bộ thông tin `DEBUG`, `TRACE` hay Exception Stack Trace vẫn được ghi lại bình thường trên terminal hoặc file log của Client mà không làm gãy giao thức giao tiếp JSON-RPC đang chạy ở `stdout`.