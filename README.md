# ZAutoReact
**ZAutoReact** is an advanced Discord bot that automatically adds emoji reactions to messages based on keywords you configure. Perfect for: - 🎮 Gaming communities - 💬 Social servers - 🎉 Event servers - 🤝 Support communities - 😂 Meme servers
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# 🎯 ZAutoReact - Complete User Guide

## Overview

**ZAutoReact** is an advanced Discord bot that automatically adds emoji reactions to messages based on keywords you configure. Perfect for:
- 🎮 Gaming communities
- 💬 Social servers
- 🎉 Event servers
- 🤝 Support communities
- 😂 Meme servers

### Key Features
✅ Unlimited keyword-emoji pairs  
✅ Multiple emojis per keyword  
✅ Role-based filtering  
✅ Channel restrictions  
✅ Live statistics tracking  
✅ Regex pattern support  
✅ Cooldown system  
✅ Import/Export configurations  
✅ Pre-made reaction packs  

---

## Getting Started

### Prerequisites
- **Administrator permissions** on your Discord server
- Bot must have **Add Reactions** permission in channels where you want it to work


1. Run the command using either:
   - **Slash Command**: `/zautoreact`
   - **Prefix Command**: `!zautoreact` (or your server's prefix)
2. You'll see the main dashboard with all available options

**💡 Hybrid Commands:** This cog supports **both slash commands and prefix commands**, so you can use whichever you prefer!

That's it! Now let's configure your reactions.

---

## Main Dashboard

When you run `/zautoreact` OR `[P]zautoreact` , you'll see the control panel with these buttons:

| Button | Description |
|--------|-------------|
| 📝 **Reactions** | Manage keyword → emoji mappings |
| 👥 **Roles** | Set which roles can trigger reactions |
| 📺 **Channels** | Choose which channels reactions work in |
| 🚫 **Blacklist** | Block specific users from triggering reactions |
| 📊 **Statistics** | View usage stats and set up live feed |
| ⚙️ **Settings** | Advanced configuration options |
| 📦 **Import/Export** | Save/load configurations and use preset packs |
| 🔄 **Toggle System** | Enable/disable the entire reaction system |

### Dashboard Information Display

The dashboard shows you at a glance:
- 🟢/🔴 **System Status** - Whether reactions are active
- **Statistics** - Number of active reactions and total triggers
- 🧪 **Test Mode** - If enabled, only admins see reactions
- **Role Filter** - Number of required roles (or "All users")
- **Channel Filter** - Number of allowed channels (or "All channels")
- **Blacklisted Users** - Number of blocked users
- **Active Features** - List of enabled features
- **Logging Channel** - Where activity is logged
- 🏆 **Top Reaction** - Most triggered keyword

---

## Features Guide

### 📝 Reactions Management

This is where you create and manage your keyword → emoji mappings.

#### How to Add a Reaction

1. Click **📝 Reactions** on the main dashboard
2. Click **➕ Add Reaction**
3. Fill in the modal:
   - **Keyword/Phrase**: The text that triggers the reaction (e.g., "hello", "gg", "lol")
   - **Emojis**: The emojis to add, separated by spaces (e.g., 👋 😊 or 🎮 🏆)
4. Click **Submit**

**Example:**
- Keyword: `thanks`
- Emojis: `🙏 💚 ✨`
- Result: When someone types "thanks", the bot adds 🙏 💚 ✨ reactions

#### Viewing Your Reactions

The reactions menu shows:
- **Page navigation** (5 reactions per page)
- Each reaction with:
  - Keyword
  - Associated emojis
  - Total trigger count
  - Priority level (if set)
  - Aliases (alternative keywords)

#### Editing a Reaction

1. Use the **dropdown menu** to select the reaction you want to edit
2. Click **✏️ Edit Emojis**
3. Enter the new emojis
4. Click **Submit**

#### Removing a Reaction

1. Select the reaction from the **dropdown menu**
2. Click **🗑️ Remove**
3. The reaction is immediately deleted

#### Bulk Actions

- **🗑️ Clear All**: Removes ALL reactions (use with caution!)
- **◀️ Back**: Return to main dashboard

---

### 👥 Role Filter

Control which users can trigger reactions based on their roles.

#### How It Works
- If **no roles** are set: ALL users can trigger reactions
- If roles are set: Users must have **at least one** of the required roles

#### Adding a Required Role

1. Click **👥 Roles** on the main dashboard
2. Click **➕ Add Role**
3. Enter either:
   - **Role ID** (right-click role → Copy ID with Developer Mode on)
   - **Role Name** (exact name, case-sensitive)
4. Click **Submit**

The menu will show:
- All required roles with member counts
- "No Role Filter Active" if none are set

#### Removing a Required Role

1. Click **➖ Remove Role**
2. Enter the role ID or name
3. Click **Submit**

#### Clear All Roles

Click **🗑️ Clear All** to remove all role requirements (everyone can trigger again)

**Use Case Example:**
Set "Member" and "VIP" roles so only active members trigger reactions, not new joins or bots.

---

### 📺 Channel Filter

Restrict reactions to specific channels to avoid spam.

#### How It Works
- If **no channels** are set: Reactions work in ALL channels
- If channels are set: Reactions ONLY work in those channels

#### Adding an Allowed Channel

1. Click **📺 Channels** on the main dashboard
2. Click **➕ Add Channel**
3. Enter either:
   - **Channel ID** (right-click channel → Copy ID)
   - **Channel Name** (exact name with # symbol)
4. Click **Submit**

The menu shows:
- All allowed channels with their category
- "No Channel Filter Active" if none are set

#### Removing an Allowed Channel

1. Click **➖ Remove Channel**
2. Enter the channel ID or name
3. Click **Submit**

#### Clear All Channels

Click **🗑️ Clear All** to allow reactions in all channels again

**Best Practice:**
Limit to main chat channels to keep reactions meaningful and avoid overwhelming quiet channels.

---

### 🚫 User Blacklist

Prevent specific users from triggering reactions.

#### When to Use
- Block spam accounts
- Prevent abuse of the reaction system
- Temporarily disable for problematic users
- Keep reactions quality-focused

#### Adding a User to Blacklist

1. Click **🚫 Blacklist** on the main dashboard
2. Click **➕ Add User**
3. Enter either:
   - **User ID** (right-click user → Copy ID)
   - **@mention** (e.g., @username)
4. Click **Submit**

The menu displays:
- All blacklisted users (up to 20 shown)
- User mentions and names
- Note if user left the server

#### Removing from Blacklist

1. Click **➖ Remove User**
2. Enter the user ID or mention
3. Click **Submit**

#### Clear All Blacklisted Users

Click **🗑️ Clear All** to unblock everyone at once

---

### 📊 Statistics

Track your reaction system's performance with detailed analytics.

#### Statistics Display

The stats embed shows:

**Overall Statistics:**
- 📈 **Total Triggers**: How many times reactions have been added
- **Unique Keywords**: Number of different keywords used
- **Average per Keyword**: Mean triggers across all keywords

**Top Reactions:**
- 🥇🥈🥉 Top 3 reactions with medals
- Up to 15 top reactions displayed
- Visual bar graph showing relative popularity
- Percentage of total triggers
- Trigger count for each keyword

#### Live Stats Feed

Set up auto-updating statistics in a channel!

**Setting Up Live Feed:**

1. Click **📊 Statistics**
2. Click **📍 Post to Channel**
3. Enter the channel ID or name where you want the live feed
4. Click **Submit**

**Features:**
- ✅ Auto-updates every **9 minutes**
- ✅ Shows real-time data
- ✅ Professional embed design
- ✅ Replaces old feed if you set a new channel

**Managing Live Feed:**

- **🔄 Refresh Now**: Manually update the live feed immediately
- **🗑️ Clear Live Feed**: Remove the live stats message and disable auto-updates

**Use Cases:**
- Showcase popular reactions in a stats channel
- Monitor engagement trends
- Community transparency
- Fun competitive element

---

### ⚙️ Advanced Settings

Fine-tune how the reaction system behaves.

#### Core Settings

| Setting | Description | Default |
|---------|-------------|---------|
| **React to Embeds** | Whether to react to messages containing embeds | ✅ Enabled |
| **React to System Messages** | React to join/leave/boost messages | ❌ Disabled |
| **Case Sensitive Matching** | "Hello" vs "hello" treated differently | ❌ Disabled |
| **Regex Pattern Support** | Use advanced regex patterns like `^hello.*world$` | ❌ Disabled |

**Toggle Buttons:**
- 📎 **Toggle Embeds**: Turn embed reactions on/off
- 🔔 **Toggle System**: Turn system message reactions on/off
- 🔤 **Toggle Case Sensitive**: Turn case sensitivity on/off
- 🔍 **Toggle Regex**: Turn regex pattern matching on/off

#### Rate Limiting & Testing

**⏱️ Set Cooldown:**
- Click **⏱️ Set Cooldown**
- Enter seconds between reactions per user
- `0` = no cooldown
- Prevents spam from single users
- Example: Set to `60` for 1-minute cooldown

**📏 Set Max Reactions:**
- Click **📏 Set Max Reactions**
- Enter max reactions per message (1-99)
- Prevents overloading messages with emojis
- Example: Set to `3` for maximum 3 emojis per message

**🧪 Toggle Test Mode:**
- Click **🧪 Toggle Test Mode**
- When enabled: Reactions ONLY visible to administrators
- Perfect for testing new keywords before going live
- Toggle again to disable and make reactions public

#### User Management & Logging

**📝 Set Log Channel:**
- Click **📝 Set Log Channel**
- Enter channel ID or name (or "none" to disable)
- Logs every time reactions are triggered
- Shows:
  - Who triggered the reaction
  - Which channel
  - How many reactions added
  - Message preview

**Log Embed Example:**
```
🎯 Reaction Triggered
Reactions added to message by @User

Channel: #general
Reactions Added: 3
Message: Thanks for the help everyone!
```

---

### 📦 Import/Export

Share configurations between servers or backup your setup.

#### 📤 Export Configuration

**How to Export:**

1. Click **📦 Import/Export**
2. Click **📤 Export Config**
3. Bot sends you a `.json` file via DM or ephemeral message

**What's Included:**
- All reaction keyword-emoji pairs
- Embed settings
- System message settings
- Case sensitivity
- Regex enabled/disabled
- Max reactions per message
- Cooldown settings
- Timestamp and version

**Use Cases:**
- Backup before making changes
- Share your setup with other servers
- Transfer between test and production servers

#### 📥 Import Configuration

**How to Import:**

1. Click **📦 Import/Export**
2. Click **📥 Import Config**
3. A modal appears with two fields:
   - **Paste JSON Config**: Paste the entire JSON content
   - **Mode**: Type `merge` or `replace`

**Import Modes:**
- **merge**: Keeps existing reactions, adds new ones (recommended)
- **replace**: Deletes all current reactions, uses only imported ones

**Example Import:**
```json
{
  "reactions": {
    "hello": ["👋", "😊"],
    "goodbye": ["👋", "😢"]
  },
  "react_to_embeds": true,
  "case_sensitive": false
}
```

---

## 🎁 Quick Start Packs

Pre-configured reaction sets you can load instantly!

### 😂 Meme Pack

Perfect for casual, fun communities.

**Includes:**
- `lol` → 😂 🤣
- `lmao` → 🤣 💀
- `dead` → 💀 ⚰️
- `bruh` → 🗿
- `based` → 😎 🔥
- `ratio` → 📉
- `cap` → 🧢
- `no cap` → 🚫 🧢
- `W` → 🏆
- `L` → 💩

**To Load:**
1. Go to **📦 Import/Export**
2. Click **😂 Meme Pack**
3. Instantly adds all reactions!

### 💚 Support Pack

Great for helpful, friendly communities.

**Includes:**
- `thanks` → 🙏 💚
- `thank you` → 🙏 💚
- `help` → 🆘 ❓
- `nice` → 👍 ✨
- `good job` → 👏 ⭐
- `welcome` → 👋 😊
- `congrats` → 🎉 🎊
- `sorry` → 😔 💙

**To Load:**
1. Go to **📦 Import/Export**
2. Click **💚 Support Pack**
3. Reactions ready to use!

### 🎮 Gaming Pack

Ideal for gaming communities.

**Includes:**
- `gg` → 🎮 🏆
- `ez` → 😎
- `clutch` → 🔥 💪
- `rip` → 💀 ⚰️
- `noob` → 🤡
- `pro` → 👑 ⭐
- `hacker` → 🤖
- `lag` → 😤 ⏱️

**To Load:**
1. Go to **📦 Import/Export**
2. Click **🎮 Gaming Pack**
3. All gaming reactions loaded!

**Note:** Packs **merge** with existing reactions, so you can load multiple packs!

---

## 💡 Tips & Best Practices

### Keyword Strategy

✅ **DO:**
- Use common words your community says
- Add multiple emojis for popular keywords
- Test with Test Mode first
- Use lowercase keywords (unless case-sensitive is on)
- Create keyword variants (e.g., "ty", "thanks", "thx")

❌ **DON'T:**
- Use very common words like "the" or "a" (too many triggers)
- Overload with too many reactions per message
- Forget to set cooldowns on busy servers

### Performance Optimization

1. **Set Max Reactions**: Keep it at 3-5 for best user experience
2. **Use Cooldowns**: 30-60 seconds on active servers prevents spam
3. **Channel Filtering**: Limit to main channels only
4. **Role Filtering**: Exclude brand new members if needed

### Engagement Boosting

- 📊 Post live stats to create friendly competition
- 🎁 Use themed packs for events (load Gaming Pack during tournaments)
- 🔄 Rotate keywords seasonally to keep things fresh
- 📝 Ask community for keyword suggestions

### Security & Moderation

- 🚫 Blacklist spammers immediately
- 🧪 Use Test Mode when adding risky keywords
- 📝 Enable logging to monitor for abuse
- 👥 Use Role Filter to prevent raid accounts from triggering

---

## 🔧 Troubleshooting

### Reactions Not Working

**Problem:** Bot isn't adding reactions to messages

**Solutions:**
1. ✅ Check if system is enabled (🟢 on dashboard)
2. ✅ Verify bot has **Add Reactions** permission in the channel
3. ✅ Check if channel is in allowed channels list (if filter is active)
4. ✅ Check if user has required role (if role filter is active)
5. ✅ Ensure user isn't blacklisted
6. ✅ Verify Test Mode is off (unless you're an admin)
7. ✅ Check if cooldown is active for that user

### Only Admins See Reactions

**Problem:** Reactions work for you but not regular users

**Solution:** Test Mode is enabled! Turn it off:
1. Go to **⚙️ Settings**
2. Click **🧪 Toggle Test Mode**
3. Reactions now visible to everyone

### Keyword Not Triggering

**Problem:** Specific keyword doesn't work

**Solutions:**
1. ✅ Check spelling of keyword (case-sensitive if enabled)
2. ✅ Verify keyword is in the reactions list
3. ✅ Test keyword in allowed channel
4. ✅ Ensure message contains the keyword exactly
5. ✅ If using regex, verify pattern is correct

### Too Many Reactions

**Problem:** Messages get overloaded with emojis

**Solutions:**
1. Lower **Max Reactions per Message** (⚙️ Settings)
2. Add a **Cooldown** (⚙️ Settings)
3. Remove or reduce emojis for common keywords
4. Use Channel Filter to limit scope

### Live Stats Not Updating

**Problem:** Stats feed isn't refreshing

**Solutions:**
1. Wait 9 minutes (auto-update interval)
2. Use **🔄 Refresh Now** for immediate update
3. Verify bot has **Send Messages** permission in stats channel
4. Check if stats message was deleted (set up again if needed)

### Emoji Not Showing

**Problem:** Specific emoji doesn't get added

**Solutions:**
1. ✅ Verify emoji exists on the server (custom emojis only work on same server)
2. ✅ Use Unicode emojis for cross-server compatibility
3. ✅ Check bot has **Use External Emojis** permission (for custom emojis)

---

## 📞 Additional Support

**Need More Help?**
- Check the bot's response messages for specific error details
- Review your configuration settings carefully
- Test with a single simple reaction first
- Use Test Mode to debug without affecting users

**Credits:**
Made by TheHolyOneZ | ZAutoReact

**LICENSE**
Can be found from line 7-91


---

## 🎓 Quick Reference Card

| I want to... | Go to... | Click... |
|--------------|----------|----------|
| Add a reaction | 📝 Reactions | ➕ Add Reaction |
| Edit existing reaction | 📝 Reactions | Dropdown → ✏️ Edit |
| Remove a reaction | 📝 Reactions | Dropdown → 🗑️ Remove |
| Limit to specific roles | 👥 Roles | ➕ Add Role |
| Limit to specific channels | 📺 Channels | ➕ Add Channel |
| Block a user | 🚫 Blacklist | ➕ Add User |
| See statistics | 📊 Statistics | - |
| Set up live stats | 📊 Statistics | 📍 Post to Channel |
| Change cooldown | ⚙️ Settings | ⏱️ Set Cooldown |
| Test new reactions | ⚙️ Settings | 🧪 Toggle Test Mode |
| Save my setup | 📦 Import/Export | 📤 Export Config |
| Load a preset pack | 📦 Import/Export | 😂/💚/🎮 Pack buttons |
| Turn system off/on | Main Dashboard | 🔄 Toggle System |

---

**Enjoy using ZAutoReact! 🎉**
