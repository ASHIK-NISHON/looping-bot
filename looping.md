# looping 🤖

Your personal Discord assistant. It obeys **only you** (checked by your Discord user ID) and politely turns everyone else down.

- **Talk to it like a member:** @mention it, reply to one of its messages, or DM it.
- **Everyone else who DMs the bot** gets: *"Sorry @name 🙏 I'm not a human. I was created to help the admins of **Your Server**..."*, a warning not to spam, and an **📝 Ask the admins** button. Their messages are **not** forwarded to you.
- **Everyone else who tags or replies to the bot in a server** only gets: *"@name I was created to help only the admins of **This Server**, so you're not allowed to mention me."* The help offer and its button are never posted in public channels.
- **Help requests:** the button opens a short form. What they write is DMed as a "🆘 Help request" to the owners you pick with `helpdesk` (every owner until you change it). Reply to it to answer them.
- **Orders:** `say`, `dm`, `contacts`, `announce`, `ai`, `status`, `ping`, `uptime`, `servers`, `invite`, `helpdesk`, `whois`, `help`, `reload`. "Everyday use" below has examples.
- **AI announcements (optional):** `announce #announcements -ai remind everyone the gaming live is at 11 pm`. Gemini writes it, and you check, restyle or edit it before anything is posted. See "AI announcements" below.
- **Conversations you start:** when someone you messaged with `dm` (or answered) writes back, that DM is forwarded to you. Send `contacts` to see these people and remove the ones you don't need.
- **Editable chat:** greetings and other replies live in `data/replies.json`. Edit the file and send `reload`.

---



| Permission | Why the bot needs it |
|---|---|
| View Channels, Read Message History | See the channel and the messages you reply to |
| Send Messages, Send Messages in Threads | Talk |
| Embed Links | help, announce, whois and forwarded DMs are embeds |
| Attach Files | Copy your attachments in `say`/`dm`/`announce` |
| Manage Messages | **Only** for deleting your command message when you choose "delete" |

The bot never asks for Administrator.

**Optional:** to let announcements ping @everyone or @here, give the bot's role **Mention @everyone, @here, and All Roles** in the announcement channel. Without it, the post still goes out, but the ping notifies nobody. The preview warns you.


**If the bot can't see or talk in a channel:**
- Check **Server Settings → Roles → looping**.
- Check the channel's **Edit Channel → Permissions**.
- A channel override can block the bot even if its role allows it.

**DMs:** the bot can only DM people who share a server with it and who allow DMs from server members. Your own DMs from that server must be open too, or forwarding to you fails.

---

## Everyday use

Start every message with a tag (`@looping ...`), reply to the bot, or DM it. In DMs you don't need the tag.

| You want to… | Send |
|---|---|
| See everything the bot can do | `@looping help` |
| Post a message as the bot | `@looping say hi to @Priya, @Sam` |
| Post it and delete your command | `@looping say -d Welcome everyone!` |
| DM someone | `@looping dm @Priya Your role is ready` |
| Post an announcement | `@looping announce #announcements Game night \| Tonight at 9 PM` |
| Announce and ping everyone | `@looping announce -everyone #announcements Server update \| We're back online` |
| Let AI write the announcement | `@looping announce -d #announcements -ai remind everyone the gaming live is at 11 pm` |
| Write it privately first | DM the bot: `announce #announcements -ai remind everyone the gaming live is at 11 pm` |
| Ask AI anything | `@looping ai give me 3 names for our weekly tournament` |
| Ask members whether they like the bot (poll) | `@looping ask everyone do they like you` |
| Change the bot's status | `@looping status watching over the server` · `@looping status offline` |
| Check who someone is | `@looping whois @Priya` |
| See the people whose DMs reach you | `@looping contacts` |
| Manage servers or the home server | `@looping servers` |
| Choose who gets help requests | `@looping helpdesk` |

## Commands

The full list. Every command works in servers and DMs unless the table says otherwise.

| Command | What it does |
|---|---|
| `help` / `help <command>` | Everything the bot can do. Built automatically, so new commands and replies appear on their own |
| `say [-d\|-k] <text>` | Servers only. Posts your text in this channel, word for word. `say @Priya I love you` → "@Priya I love you". After a greeting or wish, "to" is dropped: `say hi to @Priya, @Sam` → "hi @Priya, @Sam". Pings only the people you tag, never @everyone or roles |
| `dm [-d\|-k] <@user\|userID> <text>` | DMs them "📩 Message from looping: <text>". Attachments are copied too |
| `contacts` | Opens your contact list (in DMs) with a menu and buttons to remove people. See "Managing contacts" below |
| `contacts add\|remove <@user\|userID>` | Adds or removes one person directly. `keep` works like `add` |
| `announce [-d\|-k] [-everyone\|-here] <#channel\|channelID> [Title \|] <text>` | Posts a styled embed. Attach an image to show it in the post. `-everyone` or `-here` pings. In DMs, type the channel name (`#announcements`) or paste its ID |
| `announce [-d\|-k] [-everyone\|-here] <#channel> -ai <what to write>` | Gemini writes the announcement, and you check it first. See "AI announcements" below |
| `ai <question>` | Ask Gemini anything. `ai` on its own shows whether AI works, which models it uses, and how often it's been used |
| `status playing\|watching\|listening\|competing <text>` | Sets the activity, e.g. `status watching over looping` |
| `status online\|idle\|dnd\|invisible`, `status clear` | Sets the online status or removes the activity. `busy`, `away` and `offline` work too (`offline` means invisible). `status` alone shows the current one. Saved across restarts |
| `servers` | Opens the server panel: details, home server, leave. See "Managing servers" below |
| `helpdesk` | Opens a menu to choose which owners get help requests. See "Choosing who gets help requests" below |
| `helpdesk add\|remove\|only <owner>`, `helpdesk all` | Changes it directly. `<owner>` is a tag, an ID, their `BOSS_NAME`, or `me` |
| `ping`, `uptime`, `invite` | Speed, time online, and the install link |
| `whois [@user\|userID]` | Account age, server join date, top roles, avatar |
| `reload` | Re-reads `data/replies.json` |

**Short names:** `commands` = `help`, `pm` = `dm`, `contact` = `contacts`, `gemini` = `ai`, `guilds` = `servers`, `userinfo` = `whois`.

**Delete or keep your command:** in a server, `say`, `dm` and `announce` show a preview with these buttons:
- **🗑️ Send & delete mine**
- **📌 Send & keep mine**
- **✖️ Cancel**

Only you can press them. If nobody clicks within 60 seconds, nothing is sent. To skip the question, put `-d` (send, then delete your message) or `-k` (send and keep it) after the command, e.g. `@looping say -d @Priya hi`. In DMs, orders run straight away.

**Help requests from everyone else:**
1. Someone who isn't an owner DMs the bot. They get the "I'm not a human..." reply with the **📝 Ask the admins** button (at most once every 30 seconds per person). Nothing is forwarded to you. If they tag the bot in a server instead, they only get the short "you're not allowed to mention me" reply, also at most once every 30 seconds.
2. They press the button and write their request (10 to 1000 characters) in the form. Each person can send one request every 5 minutes.
3. The owners picked with `helpdesk` (every owner by default) get a "🆘 Help request" embed by DM, showing who sent it, which server it's about, and where they asked.
4. Press **Reply** on that embed and type your answer. The bot DMs it to them as "📩 Message from looping: ..." and reacts ✅.
5. The button and the Reply step keep working after restarts.

**Talking through DMs:**
1. When someone you messaged with `dm` (or answered through a help request) writes back, you get a "📨 New DM" embed.
2. Press **Reply** on that embed and type your answer. The bot sends it to them and reacts ✅.
3. Don't need them any more? Press **🚫 Remove contact** under the embed. From then on they get the "Ask the admins" button. The button turns into **↩️ Undo: keep as contact** in case you change your mind.
4. All of this keeps working after restarts, even on old messages.

People you've messaged get "📬 Passed to looping!" when they write back. Forwarding is capped at 5 messages per minute per person.

**Managing contacts:** everyone you `dm` (or answer through a help request) becomes a contact, and their DMs keep coming to you until you remove them.
1. Send `contacts`. In a server, the bot sends the list to your DMs, because it shows who you talk to.
2. The list shows each contact with a clickable mention and the date they were added. Owners aren't listed: they can always talk to the bot.
3. **Remove:** pick one or more people in the menu, then press **🗑️ Remove**. From then on they get the "Ask the admins" button instead. You can also press **🚫 Remove contact** under any "📨 New DM" from them.
4. **Keep:** do nothing. Everyone you don't remove stays.
5. **Add:** send `contacts add @user`, or just `dm` them.
6. Press **✅ Done** when you're finished. The buttons also stop working after 10 minutes or a restart. Send `contacts` again for a fresh list.

Only owners can press the buttons. With more than 10 contacts, use **◀️ Back** and **▶️ Next** to page through them.

**Managing servers:** send `servers`. The panel opens where you sent it.
1. The list shows every server the bot is in, with member counts. 🏠 marks the home server.
2. Pick a server in the menu to see its details: ID, members, owner, when it was created, when the bot joined, and whether the bot's role is missing any of the 7 permissions it needs.
3. **🏠 Set as home server:** strangers who DM the bot are told about this server.
4. **🚪 Leave server:** the bot asks "Leave this server?" first. To bring it back, someone with **Manage Server** there has to add it again with the invite link. Leaving the home server also clears it.
5. **◀️ All servers** goes back to the list, and **✅ Done** closes the panel. Like `contacts`, the buttons stop working after 10 minutes or a restart, and only owners can press them.

**Choosing who gets help requests:** send `helpdesk`. The panel opens where you sent it.
1. It lists every owner from `OWNER_ID`. 📬 means they get help requests, 🔕 means they don't.
2. Pick the owners who should get them in the menu. The choice is saved straight away and kept after restarts.
3. **👥 Everyone** sends them to every owner again. **✅ Done** closes the panel.
4. At least one owner always gets them: the menu can't be emptied, and `helpdesk remove` refuses to remove the last one.

Without the panel:
- `helpdesk only me`: only you get them.
- `helpdesk remove friend` / `helpdesk add friend`: take an owner out or put them back. Use their `BOSS_NAME`, a tag, or their ID.
- `helpdesk all`: every owner again.

This only changes help requests. Forwarded DMs from your contacts still go to the first `OWNER_ID`. Any owner can change the setting. If you picked only some owners, owners you add to `OWNER_ID` later don't get help requests until you add them. If none of the picked owners is still in `OWNER_ID`, help requests go to every owner.

## AI announcements (Gemini)

**Write an announcement:**

```
@looping announce -d #announcements -ai remind everyone that the gaming live is at 11 pm
```

- The text after `-ai` is your instruction. Brackets are fine: `-ai[...]`.
- Gemini writes in the language you use, and doesn't invent prizes, links or game names.
- **Use it from DMs** to keep the draft private: `announce #announcements -ai ...`. Type the channel name as plain text. The bot looks in your home server first, then in all its servers.
- Attach an image to the command, and it's shown in the post.

**The draft:** the bot replies with a preview and these controls:

| Control | What it does |
|---|---|
| 🎨 Style menu | Rewrites it as Best fit, Hype, Friendly, Formal, Short or Funny |
| 🗑️ Post & delete mine / 📌 Post & keep mine | Posts it, and deletes or keeps your command. With `-d`, `-k` or in DMs, there's one **📢 Post** button |
| 🔔 Ping @everyone / 🔕 Don't ping | Turns the ping on or off. `-everyone` or `-here` in the command turns it on from the start |
| 🔄 Rewrite | A fresh version of the same request |
| 💬 Ask for changes | Tell Gemini what to change, e.g. "add that the prize is 500 coins, and make it shorter" |
| ✏️ Edit | Change the title, the text or the event time yourself |
| ✖️ Cancel | Nothing is posted |

Nothing is posted until you press Post, even with `-d`, because AI can get details wrong. Only owners can use the controls. They stop working after 10 minutes without a click, or after a restart. The draft text stays, so you can copy it.

**Event times:** when the request mentions a time ("11 pm tonight"), the post gets a **🕒 When** line. Discord shows it in each reader's own time zone, with a live countdown ("in 3 hours"). The preview shows the time it understood. If it's wrong, press **✏️ Edit**. Times are read in this computer's time zone. If the bot runs somewhere else, set `UTC_OFFSET` in `.env`, e.g. `UTC_OFFSET=+05:30`.

**Free limits and backup model:** Google's free tier allows a limited number of requests per day for each model ([check yours in AI Studio](https://aistudio.google.com/rate-limit)). Every draft, rewrite, style change and `ai` question counts as one. The daily quota resets at midnight Pacific time. The bot uses `gemini-3.8-flash` first. When it's busy or out of quota, `gemini-3.5-flash-lite` writes instead, and the busy model is skipped for 10 minutes. The preview shows which model wrote the draft. To change the models, set `GEMINI_MODEL` in `.env`.

**Privacy:** the bot sends Gemini your instruction, the server and channel name, your `BOSS_NAME` and the current time. It sends no other messages. On the free tier, Google may use what you send to improve its products, so keep private details out of AI requests. The log records model names and error codes only, never your text.

## Built-in chat replies

Anything that isn't a command gets a chat reply from `data/replies.json`. These come with the bot:

| Say something like | The bot |
|---|---|
| `go offline` | Answers "Ok boss, I am vanishing now.... 👻". It only says it. To really look offline, send `status offline` |
| `ask everyone do they like you`, `ask others if they like you` | Posts a friendly message with a 24-hour poll "Do you like me? 🤖". Servers only, and it needs the **Create Polls** permission |
| `who are you`, `introduce yourself` | Posts its introduction, which names and mentions every owner |
| `what can you do` | Points you to `help` |
| `how are you`, `wassup` | Says how it's doing and asks back |
| `im fine`, `im good` / `im sad`, `im tired` | Cheers with you, or cheers you up |
| `hi`, `hello`, `hey` | Greets you |
| `good morning` / `good night` | Wishes you a good day or night |
| `thanks`, `love you`, `good bot` | Answers kindly |
| `bye`, `see you` | Says goodbye |

Anything else gets a reply like "Sorry boss, I didn't quite get that 🤔". A tag with no text gets one like "Yes boss? 👀". Only owners get these replies. Everyone else gets the replies described at the top. The next section shows how to add your own.
