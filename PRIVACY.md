# Privacy in Meeting Reply Assistant 0.5.1

[Back to the guide](README.md) · [Tiếng Việt](#tiếng-việt)

Get permission from participants and follow your workplace rules before using meeting data. Avoid confidential details in notes or your profile. Check which provider is marked **Đang dùng**.

## What moves where

| Action | Data flow |
| --- | --- |
| Open Slack or Teams in Chrome | A content script observes visible Huddle or Teams captions. It can send speaker names and caption text to the extension even while the panel is idle. The listening controller ignores them for suggestions until you start reading. The panel may show an availability hint in audio mode. |
| Start tab audio | The selected tab’s sound goes to Chrome speech recognition, which may use a remote service, or to Deepgram if selected. Tab sound can include notifications and other audio. The extension does not need microphone input for this mode. |
| Request a suggestion | A local question detector or **Gợi ý ngay** triggers a request. The selected service receives the question, up to about one minute of recent finalized dialogue with speaker labels, your profile and meeting notes, and response instructions. |
| Connect a provider | The panel can check saved API keys by requesting model lists on startup and when keys change, even when a source is switched off. It can also contact the installed Windows bridge to check Claude Code status and prepare a process. These checks do not require a meeting transcript. |
| Use Claude CLI | The native bridge passes the prompt to Claude Code on Windows. The CLI can communicate with its service. Running the bridge locally does not make generation offline. |

**Project knowledge** is stored locally in Chrome. The extension reads imports on the device. It does not upload the original file. In hybrid and flexible modes, generation requests can include the active project's name, context, meeting notes and up to five relevant question and answer pairs. The profile in Settings is shared across projects. Verbatim mode skips AI generation. Speech recognition and provider checks are separate.

**Prepare interview** is an exception to the five-pair limit. Clicking it sends the selected project's full context, questions, answers and translations to Claude CLI in one initial turn. Each subsequent turn sends the question, recent dialogue, profile and notes to the same CLI process. [Claude Code can resend the accumulated context to Anthropic on each request](https://code.claude.com/docs/en/prompt-caching). The bridge uses `--no-session-persistence` to disable resumable transcripts. Pausing capture retains the session. End the interview or close the panel to close it. A superseded turn can still finish in Claude and remain in this session's context.

The extension calls configured services directly. Their retention practices and account terms apply. Stopping does not recall requests that have already been sent.

## What stays in Chrome

- **Saved locally** in [Chrome extension storage](https://developer.chrome.com/docs/extensions/reference/api/storage): provider settings, keys, display name, project profile, meeting notes and preferences. The extension does not add its own encryption. Hiding or disabling a key does not delete it. Clear the field and leave it to save. Check settings again before sharing the device.
- **In memory** while the side panel is open: a recent transcript buffer, the current answer and up to five previous sets of suggestions. The extension does not write an audio recording or transcript file. **Dừng đọc** and **Dừng nghe** clear the active transcript context and cancel pending generation. Completed suggestions can remain visible until the panel closes.
- **Before the next call**, remove old notes and check your profile. Closing the floating window alone does not stop listening. Share only the intended window or tab.

## Tiếng Việt

**Kho kiến thức** được lưu trong Chrome. Tiện ích đọc tệp trên máy và không tải tệp gốc lên dịch vụ AI. Trong chế độ **Kết hợp** và **Linh hoạt**, yêu cầu tạo gợi ý có thể kèm tên, bối cảnh, ghi chú và tối đa 5 cặp hỏi đáp liên quan của dự án đang chọn. Hồ sơ trong Cài đặt dùng chung cho mọi dự án. **Nguyên văn** bỏ qua bước tạo gợi ý bằng AI. Dịch vụ nhận dạng giọng nói và việc kiểm tra kết nối nguồn AI vẫn hoạt động riêng.

Xin phép người tham gia trước khi xử lý nội dung cuộc họp. Khi Slack hoặc Teams có phụ đề, tiện ích có thể đọc và chuyển dòng chữ cùng tên người nói bên trong Chrome. Thanh bên chỉ dùng các dòng này để gợi ý sau khi bạn bấm **Bắt đầu đọc**. Khi dùng **Âm thanh tab**, tiếng từ tab có thể được xử lý bởi dịch vụ nhận dạng của Chrome hoặc Deepgram.

Khi tạo gợi ý, nguồn AI nhận câu hỏi, hội thoại gần đây kèm tên người nói, thông tin dự án và ghi chú đã lưu. Claude CLI cũng có thể gửi dữ liệu ra dịch vụ bên ngoài. Khi mở thanh bên, tiện ích có thể kiểm tra các khóa API đã lưu và trạng thái Claude CLI.

**Chuẩn bị phỏng vấn** là ngoại lệ của giới hạn 5 cặp. Nút này gửi toàn bộ bối cảnh, câu hỏi, đáp án và bản dịch của dự án đã chọn tới Claude CLI một lần. Ở các lượt sau, tiện ích gửi câu hỏi và ngữ cảnh buổi họp vào cùng phiên. Claude CLI có thể gửi lại lịch sử, gồm cả kho đã nạp, đến Anthropic ở mỗi lượt. Cầu nối tắt chức năng lưu hội thoại để mở lại. Tạm dừng đọc hoặc nghe vẫn giữ phiên. Một câu trả lời bị thay thế có thể hoàn thành trong Claude và vẫn nằm trong ngữ cảnh. Bấm **Kết thúc phỏng vấn** hoặc đóng thanh bên để đóng phiên.

Khóa, hồ sơ và ghi chú được lưu trong Chrome và không có lớp mã hóa riêng của tiện ích. Tắt nguồn vẫn giữ khóa. Hãy xóa nội dung trường nếu muốn bỏ khóa hoặc ghi chú. Bấm **Dừng đọc** hoặc **Dừng nghe** để xóa ngữ cảnh đang dùng và hủy yêu cầu đang chờ. Gợi ý đã tạo vẫn có thể hiện cho tới khi đóng thanh bên. Dữ liệu đã gửi cho nhà cung cấp không thể thu hồi bằng nút dừng.
