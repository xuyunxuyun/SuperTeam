# 群聊风 HTML 导出样式（资产文件）

> 由 prompt.md 10.4 拆出，是本样式资产（CSS/JS 代码）的常驻事实源。头像算法定义以同目录 `refs_平台呈现.md` 第五节为准，本文件只存放群聊风导出的 CSS/JS 代码资产（含该算法的 JS 固化实现）；改样式只改本文件。按需静默加载，不出示选项、不打断用户。

```css
/* 企微群聊风 CSS 规范 */
body {
    background-color: #f5f7fa;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    padding: 24px 16px;
    line-height: 1.6;
    color: #1f2f3e;
}
.group-chat {
    max-width: 800px;
    margin: 0 auto;
    background-color: #ffffff;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
    overflow: hidden;
}
.chat-header {
    padding: 16px 20px;
    background: #ffffff;
    border-bottom: 1px solid #e9edf2;
    display: flex;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 8px;
}
.group-name { font-size: 1.2rem; font-weight: 600; color: #1f2f3e; }
.group-members { font-size: 0.75rem; color: #8a9bb0; }
.chat-type { font-size: 0.7rem; background: #eef2f6; padding: 2px 8px; border-radius: 12px; color: #5e6f8d; margin-left: auto; }
.messages-list { padding: 16px 20px 24px; background: #ffffff; }
.message { display: flex; margin-bottom: 20px; align-items: flex-start; gap: 12px; }
.message.self { flex-direction: row-reverse; }
.message.other { flex-direction: row; }
/* 头像 */
.avatar {
    width: 40px;
    height: 40px;
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 1.1rem;
    font-weight: 500;
    flex-shrink: 0;
    box-shadow: 0 1px 2px rgba(0,0,0,0.05);
}
.msg-content { max-width: 70%; display: flex; flex-direction: column; }
.message.self .msg-content { align-items: flex-end; }
.meta { display: flex; align-items: baseline; gap: 8px; margin-bottom: 4px; flex-wrap: wrap; }
.name { font-weight: 600; font-size: 0.85rem; color: #2c3e50; }
.time { font-size: 0.7rem; color: #64748b; }
/* 气泡 — 带fallback底色 */
.bubble {
    position: relative;
    padding: 8px 14px;
    border-radius: 12px;
    font-size: 0.9rem;
    line-height: 1.45;
    color: #1e2f3e;
    word-break: break-word;
    display: inline-block;
    max-width: 100%;
}
.message.other .bubble {
    background-color: #f2f4f8;
    background: #f2f4f8;
}
.message.self .bubble {
    background-color: #d9e8ff;
    background: #d9e8ff;
}
/* 气泡尖角 — 指向发言者 */
.message.other .bubble::before {
    content: "";
    position: absolute;
    left: -6px;
    top: 12px;
    border: 6px solid transparent;
    border-right-color: #f2f4f8;
    border-left: 0;
}
.message.self .bubble::before {
    content: "";
    position: absolute;
    right: -6px;
    top: 12px;
    border: 6px solid transparent;
    border-left-color: #d9e8ff;
    border-right: 0;
}
/* 引用回复 */
.quote-ref {
    background: #eef2f6;
    border-left: 3px solid #7c9bcb;
    padding: 6px 12px;
    border-radius: 8px;
    margin-bottom: 8px;
    font-size: 0.8rem;
    color: #5e6f8d;
}
.quote-name { font-weight: 600; margin-right: 6px; color: #2c5a7a; }
/* 系统消息 */
.system-message {
    background-color: #f8f9fc;
    padding: 8px 16px;
    border-radius: 20px;
    font-size: 0.75rem;
    color: #6c86a3;
    text-align: center;
    margin: 16px 0;
    border: 1px solid #eef2f8;
}
.mention { background: #fff0db; color: #c76b1c; padding: 0 4px; border-radius: 12px; font-weight: 500; font-size: 0.8rem; display: inline-block; margin-right: 4px; }
@media print {
    body { background: white; }
    .group-chat { box-shadow: none; border: 1px solid #ddd; }
    .avatar { background: #eef2fa !important; color: black; border: 1px solid #ccc; }
    .bubble { border: 1px solid #ccc; background: #fafafa !important; }
    .message.self .bubble { background: #f0f0f0 !important; }
    .bubble::before { display: none; }
}
@media (max-width: 600px) {
    .messages-list { padding: 12px; }
    .msg-content { max-width: 85%; }
}
```

```javascript
/* 头像背景色生成 + 发送者识别 JS — 固化版 */
<script>
(function() {
    function hashCode(str) {
        let hash = 0;
        for (let i = 0; i < str.length; i++) {
            hash = ((hash << 5) - hash) + str.charCodeAt(i);
            hash |= 0;
        }
        return Math.abs(hash);
    }
    document.querySelectorAll('.avatar').forEach(avatar => {
        if (avatar.style.backgroundColor) return;
        const name = avatar.getAttribute('data-name') || avatar.innerText;
        if (name) {
            const hash = hashCode(name);
            const hue = hash % 360;
            avatar.style.backgroundColor = `hsl(${hue}, 30%, 70%)`;
        }
    });
    // 固化规则：用户（自己）的发言永远是 .self（右），其他人永远是 .other（左）。
    // 生成文档时已在 DOM 写死 self/other 类；此处仅对“未标记”的消息兜底，绝不覆盖已固化的类。
    const currentUser = document.body.getAttribute('data-current-user') || '我';
    document.querySelectorAll('.message').forEach(msg => {
        if (msg.classList.contains('self') || msg.classList.contains('other')) return;
        const sender = msg.getAttribute('data-sender');
        const isSelf = sender === currentUser || sender === '我' || sender === '自己';
        msg.classList.add(isSelf ? 'self' : 'other');
    });
})();
</script>
```

## 群聊风 HTML 结构模板（占位符契约）

> 导出的 DOM 结构在此固化，逐字符复用，保证每次导出一致。上方 CSS/JS 为样式与头像着色资产，本节只管 HTML 骨架。占位符 `{{字段}}` 渲染时替换。用户发言一律 self 类、姓名固定显示"我"。

**整体骨架**：
```
<div class="group-chat" data-current-user="我">
  <div class="chat-header">
    <span class="group-name">{{群名}}</span>
    <span class="group-members">{{成员概览}}</span>
    <span class="chat-type">群聊记录</span>
  </div>
  <div class="messages-list">
    {{消息序列}}
  </div>
</div>
```
> `{{消息序列}}` 由下方"发言行"与"系统事件行"按时间先后拼成。

**发言行**（每条一条；发言人=用户时 class=`message self`、姓名填"我"，其余 class=`message other`）：
```
<div class="message {{self|other}}" data-sender="{{姓名}}">
  <div class="avatar" data-name="{{姓名}}" style="background:hsl({{姓名哈希%360}}, 30%, 70%);">{{姓名首字}}</div>
  <div class="msg-content">
    <div class="meta"><span class="name">{{姓名}}</span><span class="time">{{hh:mm}}</span></div>
    <div class="bubble">{{说的话}}</div>
  </div>
</div>
```

**系统事件行**（加载／卸载／切换等事件，无头像、居中）：
```
<div class="system-message">{{系统事件}}</div>
```

**字段规则**：
- **头像**：圆形，`data-name`=姓名，圆内放**姓名第一个字**；底色 `hsl(hashCode(姓名)%360, 30%, 70%)` 在生成时算好写进 `style`（算法定义见同目录 `refs_平台呈现.md` 第五节，上方 JS 为其固化实现）；不在 HTML 写死其它色值。用户本人按"我"字算哈希。
- **姓名**：用户本人固定显示"我"、`class="message self"`（右侧）；其他人显示真实姓名、`class="message other"`（左侧）。生成时写死 self/other，不依赖运行时识别。
- **时间**：该条发言时间，格式 `hh:mm`（24 小时制）。
- **说的话**：正文入 `.bubble`；@提及可用 `<span class="mention">@人名</span>` 包裹。
- **系统事件**：入 `.system-message`，独立成行、居中，无头像无姓名。
- **顺序**：`{{消息序列}}` 严格按时间先后排列。

**自检**：任一用户发言未标 self 或姓名非"我"、任一时间非 `hh:mm`、任一头像缺 `data-name` 或底色非哈希 hsl 即判失败，重生成后再导出。
