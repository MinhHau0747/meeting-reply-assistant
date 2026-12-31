# Frequently asked questions

[Back to the guide](README.md) · [Tiếng Việt](#tiếng-việt)

### Which ZIP should I use?

Download the [Chrome ZIP](https://github.com/MinhHau0747/meeting-reply-assistant/releases/download/v0.5.1/meeting-reply-assistant-v0.5.1-chrome.zip) from the release assets. Extract it and select the inner `extension/` folder in Chrome. The automatic GitHub archives contain only documentation. See [Chrome’s guide to loading unpacked extensions](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked).

### Do I need an API key?

For prepared answers only, select **Nguyên văn** in your project. It works without an AI key. To generate alternatives, choose a provider. Claude API and Gemini use your own key. The optional Claude CLI bridge uses your existing Claude Code sign-in on Windows. Deepgram is a separate speech recognition service and needs its own key only when selected. Check your provider’s limits and pricing.

If several providers are enabled, the first ready source wins in this order: Claude API → Gemini → Claude CLI. Look for **Đang dùng**. Disable a higher-priority source to select a different one. Turning it off keeps its key saved.

### Claude CLI on Windows

API users can skip this step. Verify the ZIP checksum on the release page before running the Windows installer in `claude-cli/cai-dat-claude-cli.cmd`. It registers a native messaging host for the current user. It can offer to install Claude Code and help you sign in. Follow your organization’s software policy. If installation is blocked, use an approved API provider instead.

Check **Cài đặt → Nguồn AI → Claude CLI** for the sign-in status. To remove the bridge, close the side panel and run `claude-cli/go-cai-dat-claude-cli.cmd`. The bridge and Claude Code have separate installations.

### Why is the interview button missing?

Select a saved project, choose **Kết hợp** or **Linh hoạt**, and check that **Claude CLI** is signed in and marked **Đang dùng**. If you see a bridge update notice, close the side panel and run the installer from the 0.5.1 ZIP. Other providers can use project examples in regular suggestions. The shared CLI session is a Windows feature.

### Does stopping capture end the interview?

**Dừng đọc** and **Dừng nghe** keep the prepared session open. Use **Kết thúc phỏng vấn** to close it. If you see **Chuẩn bị lại**, check your connection and sign-in, then reload the project and start capture again. [See the interview steps](README.md#interview-mode-on-windows).

### Why did it miss a question?

1. Enable **Live captions** on Teams web or **Captions** in a Slack Huddle and keep them visible. Click **Bắt đầu đọc**. The status changes from **Đang chờ caption…** to **Đang đọc caption** when new text arrives. Check that **Tên của bạn** does not match the other speaker. Reopen the meeting tab after installing or updating.
2. For another meeting site, use **Âm thanh tab** on the tab playing the conversation. For a separate Huddle window, focus it and use **Alt + Shift + L**.
3. Check the active AI source. Try **Gợi ý ngay** before the next speaker starts. The detector uses English phrasing and punctuation, so an indirect request can still slip through.

If **Alt + Space** opens a system menu, pick another key at `chrome://extensions/shortcuts`.

### Can I use the assistant privately while sharing my screen?

A shared screen can include the floating window. Share only the intended window or tab and check the preview first. Keep the side panel open. If the floating panel is unavailable, use **Mở cửa sổ riêng**. See [Privacy](PRIVACY.md) for what providers receive.

### How do I update?

Close the side panel, replace the contents of the existing extension folder with the new build, click **Reload** at `chrome://extensions` and reopen the meeting tab. Keep your settings out of screenshots and bug reports.

## Can I give the extension to an AI tool?

Under [EULA Section 3.1](EULA.md), you need prior written permission to give an AI tool files, screenshots or recordings to copy or recreate covered parts of the extension. Asking for setup help, checking safety and troubleshooting are allowed when unrelated to copying. Remove keys, meeting details and personal information first. Earlier Apache rights and third-party licenses are preserved.

## How can I try Teams captions?

In desktop Chrome, open Teams on the web, turn on live captions, keep them visible and select **Caption của app → Bắt đầu đọc**. Wait for a new line. Teams layouts vary. If the status stays at **Đang chờ caption…**, switch to tab audio.

## Tiếng Việt

**Có thể đưa tiện ích cho AI phân tích không?** [Mục 3.1](EULA.md#tiếng-việt) cấm dùng AI để sao chép hoặc tái tạo phần được bảo vệ nếu chưa được phép trước bằng văn bản. Bạn vẫn có thể nhờ AI hướng dẫn sử dụng, kiểm tra an toàn hay chẩn đoán lỗi cho mục đích khác. Hãy xóa khóa API và thông tin cuộc họp trước khi chia sẻ.

**Dùng phụ đề Teams thế nào?** Mở Teams web, bật và giữ phụ đề hiển thị, chọn **Caption của app → Bắt đầu đọc**. Nếu không nhận được dòng mới, chuyển sang âm thanh tab.

**Không thấy nút Chuẩn bị phỏng vấn?** Chọn dự án đã lưu, dùng **Kết hợp** hoặc **Linh hoạt** và kiểm tra nhãn **Đang dùng** cạnh Claude CLI trên Windows. Nếu có cảnh báo cầu nối cũ, đóng thanh bên và chạy `claude-cli/cai-dat-claude-cli.cmd` trong bản ZIP mới. Nếu chỉ muốn tra câu đã soạn, chọn **Nguyên văn** để dùng mà không cần khóa AI.

**Tệp nhập bị thiếu câu?** Xem số câu trùng hoặc thiếu dữ liệu trong bản xem trước. Với Word và TXT, dùng `extension/knowledge-sample.txt`. Với Excel, dùng `extension/knowledge-sample.csv` và chuyển công thức thành giá trị trước khi nhập. Bấm **Thêm … câu** rồi **Lưu và sử dụng**.

**Muốn xem tất cả câu trả lời cùng lúc?** Bấm **Dọc** hoặc biểu tượng khung chữ nhật gần nút thu gọn. Bấm **Ngang** để quay lại câu đã chọn. Khi chia sẻ, chỉ chọn tab họp và kiểm tra bản xem trước.

**Tạm dừng rồi tiếp tục thế nào?** Bấm **Dừng đọc** hoặc **Dừng nghe** để giữ phiên. Bấm bắt đầu khi muốn tiếp tục. **Kết thúc phỏng vấn** đóng phiên. Nếu mất kết nối, bấm **Chuẩn bị lại** và chờ thông báo sẵn sàng trước khi bật nghe.

**Chrome báo thiếu manifest thì làm gì?** Tải [ZIP dành cho Chrome](https://github.com/MinhHau0747/meeting-reply-assistant/releases/download/v0.5.1/meeting-reply-assistant-v0.5.1-chrome.zip), giải nén rồi chọn thư mục **extension** bên trong. Hai tệp **Source code** mà GitHub tự tạo chỉ có tài liệu. Hãy tải đúng tệp có đuôi **-chrome.zip**.

**Vì sao đã nhập Gemini mà vẫn dùng Claude?** Tiện ích chọn nguồn đầu tiên đang bật và sẵn sàng. Tắt Claude API nếu muốn ưu tiên Gemini. Tắt công tắc vẫn giữ khóa đã lưu.

**Đang họp mà không thấy gợi ý?** Với Teams web hoặc Slack, bật phụ đề và bấm **Bắt đầu đọc**. Khi có lời thoại mới, trạng thái chuyển từ **Đang chờ caption…** sang **Đang đọc caption**. Kiểm tra để **Tên của bạn** không trùng tên người hỏi. Với Meet hoặc Zoom, mở tiện ích từ tab phát tiếng và bấm **Bắt đầu nghe**. Nếu chỉ sót một câu, bấm **Gợi ý ngay** khi câu đó còn mới nhất.

**Có cần cài Claude CLI không?** Chỉ cần cầu nối trên Windows nếu bạn chọn dùng tài khoản Claude Code. Người dùng API có thể bỏ qua. Nếu thiết bị chặn bộ cài, hãy dùng dịch vụ được phép hoặc liên hệ quản trị viên.

**Cập nhật thế nào?** Đóng thanh bên, thay nội dung thư mục tiện ích cũ bằng bản mới, bấm tải lại tại `chrome://extensions` rồi mở lại tab họp.
