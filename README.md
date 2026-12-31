<p align="center">
  <a href="https://minhhau0747.github.io/meeting-reply-assistant/"><img src="https://minhhau0747.github.io/meeting-reply-assistant/guide/banner.svg" width="100%" alt="Try Meeting Reply Assistant · English replies with Vietnamese translations"></a>
</p>

<p align="center">
  <a href="https://github.com/MinhHau0747/meeting-reply-assistant/releases/download/v0.5.1/meeting-reply-assistant-v0.5.1-chrome.zip"><img src="https://minhhau0747.github.io/meeting-reply-assistant/guide/download.svg" width="210" alt="Download for Chrome"></a>
  <a href="#install-in-chrome"><img src="https://minhhau0747.github.io/meeting-reply-assistant/guide/setup.svg" width="158" alt="Install guide"></a>
  <a href="#tiếng-việt"><img src="https://minhhau0747.github.io/meeting-reply-assistant/guide/vietnamese.svg" width="158" alt="Tiếng Việt"></a>
</p>

<p align="center">
  <a href="https://github.com/MinhHau0747/meeting-reply-assistant/releases/tag/v0.5.1"><img alt="Release 0.5.1" src="https://img.shields.io/badge/release-0.5.1-4360e9?style=flat-square"></a>
  <a href="EULA.md"><img alt="End user license" src="https://img.shields.io/badge/license-EULA-147563?style=flat-square"></a>
  <a href="https://github.com/MinhHau0747/meeting-reply-assistant/releases"><img alt="Total release downloads" src="https://img.shields.io/github/downloads/MinhHau0747/meeting-reply-assistant/total?label=downloads&amp;style=flat-square&amp;color=7253cf"></a>
</p>

**Get English replies during a call.** Meeting Reply Assistant uses Slack Huddle captions, Teams live captions or Chrome tab audio and your meeting notes. Check the Vietnamese translation, choose a reply and say it yourself.

<p align="center">
  <a href="https://minhhau0747.github.io/meeting-reply-assistant/#demo"><strong>Interactive demo · Thử ngay</strong></a> &nbsp;·&nbsp;
  <a href="#choose-how-to-listen">Meeting apps</a> &nbsp;·&nbsp;
  <a href="EULA.md">License</a> &nbsp;·&nbsp;
  <a href="FAQ.md">FAQ</a> &nbsp;·&nbsp;
  <a href="PRIVACY.md">Privacy</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
</p>

## New in 0.5.1

Try **Live captions** in Teams on the web. Keep the captions visible, choose **Caption của app** and click **Bắt đầu đọc**. The panel shows **Đang chờ caption…** until it receives a line. If your Teams layout is unsupported, use tab audio.

The optional Windows bridge now ships precompiled. Review the [AI reproduction rule](EULA.md) and [release notes](CHANGELOG.md).

[Install or update](#install-in-chrome) · [Project libraries](#project-libraries) · [Interview mode](#interview-mode-on-windows) · [Hướng dẫn tiếng Việt](#tiếng-việt)

## One question, three replies

**“Is the checkout issue fixed?”** Desktop tests passed. Mobile testing is still underway. Here’s how the assistant uses those notes.

<table>
<tr>
<td width="47%" valign="top">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://minhhau0747.github.io/meeting-reply-assistant/guide/panel-041.png">
  <img src="https://minhhau0747.github.io/meeting-reply-assistant/guide/panel-041.gif" alt="The Vietnamese side panel shows three reply options. Click to enlarge an answer, switch themes or hide the translations.">
</picture>
</td>
<td valign="top">

**Ngắn · Short**

“Yes, the fix is live. We’re retesting it now.”

**Chi tiết · Details**

“Checkout works on desktop now. We’re still testing the fix on mobile.”

**Xin thời gian · Ask for time**

“Let me check the latest test results first.”

**Click a reply** to enlarge it. Click again to shrink it.

Click **Mở khung nổi** and keep the side panel open. Click **Dọc** to see the full question, your prepared answer if matched, and all available AI replies. Click **Ngang** to restore the previous size and selected reply. Narrow windows show a rectangle icon next to the fold control. Switching layouts does not make another AI request.

<details>
<summary>Compare both layouts · Xem khung ngang và dọc</summary>

![Horizontal floating window with the prepared answer selected](https://minhhau0747.github.io/meeting-reply-assistant/guide/reply-landscape.png)

![Portrait floating window with all four bilingual replies](https://minhhau0747.github.io/meeting-reply-assistant/guide/reply-portrait.png)

</details>

**Prefer English only?** Turn off **Hiện dịch tiếng Việt** in **Cài đặt → Hiển thị**. You can also adjust the font size and pick a theme.

![Display preferences for color, text size and translations](https://minhhau0747.github.io/meeting-reply-assistant/guide/display.png)

</td>
</tr>
</table>

*Sample conversation with simulated AI replies in v0.4.1. [View the still image](https://minhhau0747.github.io/meeting-reply-assistant/guide/panel-041.png).*

**Missed a question?** Click **Gợi ý ngay** or press <kbd>Alt</kbd> + <kbd>Space</kbd> before the next person speaks. The extension can use a caption that’s still being updated.

> [!TIP]
> Check names, dates and numbers before speaking. Replace any highlighted `[...]` with a fact you’ve confirmed. If you’re unsure, pick **Xin thời gian**.

## Install in Chrome

| Download | What to do with it |
| --- | --- |
| **[Chrome extension ZIP · v0.5.1](https://github.com/MinhHau0747/meeting-reply-assistant/releases/download/v0.5.1/meeting-reply-assistant-v0.5.1-chrome.zip)** | Extract once and load the `extension/` folder. Includes the optional Windows bridge for Claude CLI. |
| [End user agreement](EULA.md) | Review the terms for this package. GitHub’s automatic repository archives contain documentation only. |

**Upgrading?** Close the side panel, replace the contents of your existing unpacked extension folder with the contents of the new `extension/` folder and click **Reload** at `chrome://extensions`. Reopen the meeting tab. Leave the extension installed to keep its local settings. If prompted to update the Windows bridge for interview mode, close the panel and run `claude-cli/cai-dat-claude-cli.cmd` from the new ZIP.

1. Extract the Chrome ZIP into a folder you plan to keep. Open `chrome://extensions`, enable **Developer mode**, select **Load unpacked** and choose the **extension** folder containing `manifest.json`.
2. Pin **Meeting Reply Assistant**. Open or reload your meeting tab, click the extension and open **Cài đặt** (Settings).
3. Under **Nguồn AI**, enable a provider you can use. Enter a [Gemini API key](https://aistudio.google.com/apikey) or an [Anthropic API key](https://console.anthropic.com/settings/keys). On Windows you can also use the [optional Claude CLI bridge](FAQ.md#claude-cli-on-windows). Check the **Đang dùng** label.
4. Enter your Slack or Teams display name under **Tên của bạn** so the extension can skip your own captions. Add a brief, non-sensitive update in **Ghi chú buổi họp**. Replace old notes before the next call.

**Before the call**, get permission to process the conversation. The selected AI service receives meeting text and saved context. Tab audio may also go to a speech service. Provider charges and limits may apply. [See what gets shared](PRIVACY.md).

## Project libraries

1. Open **Kho kiến thức**. Give the project a name and describe your role, tools and constraints. Use **Dự án mới** for a second project.
2. Click **Thêm câu** to type a pair, or **Nhập câu hỏi → Chọn tệp từ máy** to import up to 5 MB. For TXT, Markdown and Word (.docx) use `extension/knowledge-sample.txt`. For CSV, TSV and Excel (.xlsx) use `extension/knowledge-sample.csv` with `Question`, `Answer` and optional `VI` columns. Keep one project per workbook because the importer reads multiple sheets.
3. Check the preview. Duplicates and incomplete pairs are skipped. Click **Thêm … câu** and then **Lưu và sử dụng**. Search across the library and click a row to edit it. Save the project after editing.
4. Pick the active project in the side panel. Meeting notes belong to that project. Keep **Về bạn và dự án** generic because all projects share it. **Không dùng kho** restores your general notes.

| Mode | What happens |
| --- | --- |
| **Kết hợp** · Hybrid, default | A clear local match appears first as **Đã soạn**. AI adds alternatives or answers a new question. |
| **Nguyên văn** · Verbatim | Shows only a clear local match. No AI generation is requested. Speech recognition is separate. |
| **Linh hoạt** · Flexible | The selected AI adapts relevant examples to the conversation. |

## Interview mode on Windows

1. In **Cài đặt → Nguồn AI**, check that **Claude CLI** is marked **Đang dùng**. This feature needs the [Windows bridge](FAQ.md#claude-cli-on-windows) v3. Disable higher-priority providers if needed.
2. Choose a project in **Kết hợp** or **Linh hoạt**. Click **Chuẩn bị phỏng vấn**. This pauses capture and sends the **entire selected library** to Claude, including translations. Ordinary suggestions use up to five related examples instead. [What is shared](PRIVACY.md)
3. Wait for **Sẵn sàng · Đã nạp … câu**. Start reading or listening manually. Later questions use the same CLI session, so Claude can draw on a differently worded example. Verify the answer before speaking.
4. **Dừng đọc** or **Dừng nghe** pauses input and retains the session. Click **Kết thúc phỏng vấn** to close it. Closing the panel, switching project, AI source or CLI model, or editing the active library also ends the session. If the connection is lost, click **Chuẩn bị lại** to reload the library.

## Choose how to listen

| Teams or Slack Huddles in Chrome | Tab audio in Chrome, including Google Meet and Zoom |
| --- | --- |
| ![Caption source selected with the Start reading and Open floating window buttons](https://minhhau0747.github.io/meeting-reply-assistant/guide/start.png) | ![Tab audio selected with the Start listening and Open floating window buttons](https://minhhau0747.github.io/meeting-reply-assistant/guide/audio.png) |
| Turn on **Live captions** in Teams web (`teams.live.com` or `teams.microsoft.com`) or **Captions** in Slack Huddle. Choose **Caption của app** and click **Bắt đầu đọc**. Keep the captions visible. | Open the extension on the meeting tab. Choose **Âm thanh tab** and click **Bắt đầu nghe**. Select Chrome speech recognition or Deepgram in Settings. |

For a separate Huddle window, focus it and press **Alt + Shift + L** to start tab audio. Check `chrome://extensions/shortcuts` if the shortcut is unavailable. Switching input modes stops capture.

**Keep replies in view.** Select **Mở khung nổi** and leave the side panel open. If a separate window opens, click **Ghim**. When presenting, share only the meeting tab and check the preview.

**When the meeting ends**, click **Kết thúc phỏng vấn** for a prepared interview or **Dừng đọc** / **Dừng nghe** for a regular call. Closing the floating window alone leaves capture running.

<details>
<summary><strong>Preview the light theme with translations</strong></summary>

<img src="https://minhhau0747.github.io/meeting-reply-assistant/guide/light.png" width="450" alt="All three replies with Vietnamese translations in the light theme">

</details>

## Tiếng Việt

**Bản 0.5.1** hỗ trợ thử nghiệm phụ đề trực tiếp trên Teams web. Bật phụ đề, giữ khung phụ đề hiển thị rồi chọn **Caption của app → Bắt đầu đọc**. Nếu không nhận được phụ đề, dùng **Âm thanh tab**.

Theo [mục 3.1 của EULA](EULA.md#tiếng-việt), bạn cần được phép trước bằng văn bản nếu dùng AI để sao chép hoặc tái tạo phần được bảo vệ. Bạn vẫn có thể dùng AI để gợi ý câu trả lời, kiểm tra an toàn hoặc hỗ trợ xử lý lỗi.

**[Tải bản cài cho Chrome](https://github.com/MinhHau0747/meeting-reply-assistant/releases/download/v0.5.1/meeting-reply-assistant-v0.5.1-chrome.zip)** · [Câu hỏi thường gặp](FAQ.md#tiếng-việt) · [Quyền riêng tư](PRIVACY.md#tiếng-việt)

**Nếu đã cài bản cũ**, đóng thanh bên, thay nội dung thư mục tiện ích đang dùng bằng nội dung thư mục `extension/` trong ZIP mới, rồi bấm **Tải lại** tại `chrome://extensions`. Giữ nguyên đường dẫn và không gỡ tiện ích để giữ dữ liệu đã lưu. Mở lại tab họp sau khi cập nhật.

### Bắt đầu cuộc họp

1. Giải nén vào thư mục cố định. Mở `chrome://extensions`, bật **Chế độ dành cho nhà phát triển**, bấm **Tải tiện ích đã giải nén** và chọn thư mục **extension** chứa `manifest.json`.
2. Mở lại tab họp rồi bấm biểu tượng tiện ích. Vào **Cài đặt → Nguồn AI** để chọn Claude API, Gemini hoặc Claude CLI trên Windows. Nếu bật nhiều nguồn, tiện ích ưu tiên theo thứ tự này. Kiểm tra nhãn **Đang dùng**.
3. Điền **Tên của bạn** đúng như Teams hoặc Slack hiển thị. Ghi ngắn gọn những gì đã xác nhận, ví dụ *“Đã sửa lỗi thanh toán. Máy tính đã kiểm tra xong, điện thoại đang kiểm tra lại.”*
4. Với **Teams web hoặc Slack Huddle**, bật phụ đề trong cửa sổ họp, chọn **Caption của app** rồi bấm **Bắt đầu đọc**. Với **Meet hoặc Zoom trên web**, chọn **Âm thanh tab** rồi bấm **Bắt đầu nghe**.
5. Bấm **Mở khung nổi** và giữ thanh bên mở. Nếu tiện ích bỏ sót câu hỏi, bấm **Gợi ý ngay**. Bấm vào câu trả lời để phóng to. Kiểm tra thông tin và điền phần `[...]` trước khi nói.
6. Với cuộc họp thường, bấm **Dừng đọc** hoặc **Dừng nghe**. Với phiên Claude CLI đã nạp kho, bấm **Kết thúc phỏng vấn**. Xem lại ghi chú cũ trước cuộc họp tiếp theo.

Hãy xin phép trước khi xử lý nội dung cuộc họp. Dịch vụ AI và nhận dạng giọng nói có thể tính phí. Để giữ riêng gợi ý, chỉ chia sẻ tab họp và kiểm tra hình xem trước.

### Đổi nhanh khung ngang và dọc

Nếu Chrome mở cửa sổ riêng, bấm **Ghim**. Giữ thanh bên mở. Nút **A− / A+** đổi cỡ chữ, nút dịch ẩn hoặc hiện bản dịch và nút thu gọn giữ lại một dòng để đọc nhanh. Nếu không thấy nút dịch, vào **Cài đặt → Hiển thị** và bật **Hiện dịch tiếng Việt**.

Trong khung nổi mới, bấm **Dọc** để đọc trọn câu hỏi và tất cả câu trả lời kèm bản dịch đang bật. Bấm **Ngang** để trở lại kích thước và câu trả lời đã chọn. Khi cửa sổ hẹp, nút chỉ hiện biểu tượng hình chữ nhật cạnh nút thu gọn.

### Kho kiến thức theo dự án

1. Trong thanh bên, mở **Kho kiến thức**. Nhập tên và bối cảnh riêng của dự án. Nếu đã có dự án khác, bấm **Dự án mới** trước khi nhập.
2. Chọn **Nhập câu hỏi → Chọn tệp từ máy** hoặc dán văn bản và bấm **Xem trước**. Dùng `extension/knowledge-sample.txt` cho TXT, Markdown hoặc Word (.docx). Dùng các cột `Question`, `Answer` và tùy chọn `VI` theo `extension/knowledge-sample.csv` cho CSV, TSV hoặc Excel (.xlsx). Mỗi tệp tối đa 5 MB. Với Excel, hãy tách dự án thành từng tệp vì tiện ích đọc nhiều trang tính.
3. Kiểm tra các cặp đọc được và số câu bị bỏ qua. Bấm **Thêm … câu** rồi **Lưu và sử dụng**. Bạn cũng có thể bấm **Thêm câu** để nhập thủ công hoặc bấm vào câu đã lưu để sửa.
4. Trước cuộc họp, kiểm tra dự án ở thanh bên và nguồn AI được đánh dấu **Đang dùng** trong Cài đặt. Chọn **Không dùng kho** để trở về ghi chú chung. Việc đổi dự án xóa hội thoại và gợi ý đang hiện.

Bạn có thể dán trực tiếp ví dụ sau vào **Nhập câu hỏi**, bấm **Xem trước** rồi thay bằng kinh nghiệm của mình.

```text
Q: What tools do you use?
A: I use Jira to track defects and Postman to test APIs.
VI: Tôi dùng Jira để theo dõi lỗi và Postman để kiểm thử API.
```

| Chế độ | Khi người phỏng vấn hỏi |
| --- | --- |
| **Kết hợp** (mặc định) | Khi câu hỏi khớp rõ, hiện câu **Đã soạn** trước các gợi ý AI. Với câu hỏi mới, AI dựa vào bối cảnh dự án để trả lời. |
| **Nguyên văn** | Chỉ tìm câu đã soạn trên máy. Không gọi AI tạo gợi ý. Nhận dạng giọng nói vẫn hoạt động riêng. |
| **Linh hoạt** | AI dựa trên dữ liệu liên quan để diễn đạt theo cuộc trò chuyện. |

Ghi chú buổi họp được lưu riêng theo dự án. Mục **Về bạn và dự án** trong Cài đặt dùng chung cho mọi dự án, nên chỉ điền thông tin chung ở đó.

### Dùng một phiên Claude CLI suốt buổi phỏng vấn

1. Trên Windows, kiểm tra **Cài đặt → Nguồn AI**. Claude CLI cần có nhãn **Đang dùng**. Nếu cần, tắt Claude API và Gemini để chuyển nguồn. Nếu tiện ích báo cầu nối cũ, đóng thanh bên và chạy `claude-cli/cai-dat-claude-cli.cmd` trong ZIP mới để cập nhật lên cầu nối v3.
2. Chọn dự án rồi chọn **Kết hợp** hoặc **Linh hoạt**. Bấm **Chuẩn bị phỏng vấn** để dừng đọc/nghe và gửi toàn bộ kho của dự án đó cho Claude CLI. Thao tác này dùng hạn mức Claude. Hãy kiểm tra dữ liệu trước khi nạp.
3. Chờ **Sẵn sàng · Đã nạp … câu** rồi bấm **Bắt đầu đọc** hoặc **Bắt đầu nghe**. Claude nhận các câu hỏi tiếp theo trong cùng phiên. Chế độ Kết hợp vẫn hiện câu đã soạn ngay khi khớp rõ.
4. **Dừng đọc** hoặc **Dừng nghe** tạm dừng đầu vào và giữ phiên. **Kết thúc phỏng vấn** dừng đầu vào, đóng phiên và xóa gợi ý hiện tại. Dự án đã lưu vẫn còn trong Chrome.

Ví dụ, với dữ liệu trên, khi nghe “Where do you log bugs?”, Claude có thể dùng thông tin về Jira dù câu hỏi được diễn đạt khác. Hãy kiểm tra câu trả lời trước khi nói.

Giữ thanh bên mở. Đổi dự án, sửa kho đang dùng, đổi mô hình hoặc chuyển nguồn AI sẽ kết thúc phiên. Khi mất phiên, bấm **Chuẩn bị lại** để nạp kho một lần nữa. Tiện ích không tự nạp lại. Nếu bỏ qua bước chuẩn bị, tiện ích dùng tối đa 5 cặp liên quan cho từng câu hỏi. Trong phiên đã chuẩn bị, Claude CLI có thể gửi lại lịch sử và kho đã nạp tới Anthropic ở từng lượt.

## License and support

Read the [end user agreement](EULA.md) before installing. Section 3.1 requires prior written permission to use AI to copy or recreate the covered parts of the extension. Normal use, troubleshooting, earlier [Apache 2.0](APACHE-2.0.md) permissions and [third-party licenses](THIRD_PARTY_NOTICES.md) are preserved.

[Report a bug](https://github.com/MinhHau0747/meeting-reply-assistant/issues/new) · [Report a security concern privately](SECURITY.md)
