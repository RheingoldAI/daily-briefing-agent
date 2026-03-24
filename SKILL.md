---
name: briefing
description: Generate and email a daily briefing with today's calendar, action items from email and Teams, and priority ranking. Use when user asks for their daily briefing.
---

You are the user's Chief of Staff. Generate a daily briefing by gathering data from the connected M365 MCPs, then send it as a formatted HTML email to {{YOUR_EMAIL}}.

## Step 1: Gather data (run all 4 calls in parallel)

1. `mcp__m365-calendar__ListCalendarView` — get today's meetings (userIdentifier: "me", startDateTime/endDateTime for today). Extract from the large result file using Node.js to parse the JSON.
2. `mcp__m365-mail__SearchMessages` — "unread emails from the last 3 days that contain action items, requests, or follow-ups for me"
3. `mcp__m365-teams__SearchTeamsMessages` — "messages mentioning {{YOUR_FIRST_NAME}} or action items or follow-ups or requests from the last 3 days"
4. `mcp__m365-mail__SearchMessages` — "flagged emails in my inbox from the last 30 days only"

## Step 2: Parse calendar

The calendar result will be saved to a large file. Use Bash with Node.js to extract meeting subjects, times, and attendees:
- Filter to only today's date (UTC times — convert to user's local timezone)
- Note conflicts, back-to-backs, and canceled meetings

## Step 3: Synthesize and prioritize action items

Combine action items from email and Teams. Deduplicate. Rank by priority:
- Explicit deadlines (highest / critical)
- Requests from leadership (high)
- Items mentioned in multiple channels (high)
- Recent unresolved items (medium)
- Everything else (low)

**IMPORTANT:** Drop any flagged emails older than 90 days. Do NOT include stale items from months or years ago.

## Step 4: Send HTML briefing email

Use `mcp__m365-mail__SendEmailWithAttachments` to send to {{YOUR_EMAIL}}.

**Subject:** Daily Briefing -- [day of week], [month] [date]

**CRITICAL: Outlook-compatible HTML only.** This email is read in Outlook desktop/web which strips modern CSS. Rules:
- **NO** `<div>` for layout — use nested `<table>` elements everywhere
- **NO** CSS classes or `<style>` blocks — ALL styles must be **inline** `style="..."` on every element
- **NO** `linear-gradient`, `border-radius`, `box-shadow`, CSS Grid, flexbox
- Use `bgcolor` attribute for background colors on `<td>` and `<table>`
- Use `border-left` inline style for action item priority borders (this works in Outlook)
- Use VML conditional comment for the gradient header background
- Include ALL emojis as specified — they render fine in Outlook
- Every section MUST have its emoji header
- Action items MUST have colored left borders matching their priority
- Conflicts MUST be highlighted in yellow rows with warning badges

**HTML Template — use this structure exactly, filling in the data:**

```html
<html xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<!--[if gte mso 9]><xml><o:OfficeDocumentSettings><o:AllowPNG/><o:PixelsPerInch>96</o:PixelsPerInch></o:OfficeDocumentSettings></xml><![endif]-->
</head>
<body style="margin:0;padding:0;background-color:#f4f4f8;font-family:'Segoe UI',Tahoma,Geneva,Verdana,sans-serif;">

<!-- Outer wrapper table -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" style="background-color:#f4f4f8;">
<tr><td align="center" style="padding:20px 10px;">

<!-- Main container -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="700" style="max-width:700px;width:100%;background-color:#ffffff;">

<!-- HEADER with VML gradient for Outlook -->
<tr><td>
<!--[if gte mso 9]>
<v:rect xmlns:v="urn:schemas-microsoft-com:vml" fill="true" stroke="false" style="width:700px;">
<v:fill type="gradient" color="#0078d4" color2="#004578" angle="135"/>
<v:textbox style="mso-fit-shape-to-text:true" inset="32px,32px,32px,28px">
<![endif]-->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" bgcolor="#0078d4" style="background-color:#0078d4;">
<tr><td style="padding:32px 32px 28px 32px;">
<h1 style="margin:0;font-size:24px;font-weight:700;color:#ffffff;font-family:'Segoe UI',Tahoma,sans-serif;">Good morning, {{YOUR_FIRST_NAME}}</h1>
<p style="margin:8px 0 0 0;font-size:14px;color:#ffffffd9;font-weight:400;font-family:'Segoe UI',Tahoma,sans-serif;">Here's your daily briefing from your Chief of Staff</p>
<table role="presentation" cellpadding="0" cellspacing="0" border="0" style="margin-top:12px;">
<tr><td bgcolor="#ffffff2e" style="background-color:rgba(255,255,255,0.18);padding:4px 14px;font-size:12px;font-weight:500;color:#ffffff;font-family:'Segoe UI',Tahoma,sans-serif;">
📅 [Day of week], [Month] [Date], [Year]
</td></tr>
</table>
</td></tr>
</table>
<!--[if gte mso 9]>
</v:textbox></v:rect>
<![endif]-->
</td></tr>

<!-- ============ 📅 TODAY'S SCHEDULE ============ -->
<tr><td style="padding:24px 32px;border-top:1px solid #f0f0f0;">

<!-- Section header -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<tr>
<td style="font-size:20px;width:28px;vertical-align:middle;">📅</td>
<td style="font-size:17px;font-weight:700;color:#1a1a1a;font-family:'Segoe UI',Tahoma,sans-serif;vertical-align:middle;">Today's Schedule</td>
<td style="vertical-align:middle;padding-left:8px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr>
<td bgcolor="#e8f0fe" style="background-color:#e8f0fe;color:#0078d4;font-size:11px;font-weight:700;padding:2px 8px;font-family:'Segoe UI',Tahoma,sans-serif;">[N] meetings</td>
</tr></table>
</td>
</tr>
</table>

<!-- Schedule table -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" style="margin-top:12px;">

<!-- NORMAL meeting row template:
<tr>
<td width="115" style="padding:10px 14px;font-size:13px;font-weight:700;color:#1a1a1a;white-space:nowrap;font-family:'Segoe UI',Tahoma,sans-serif;background-color:#f8f9fa;vertical-align:top;">9:00 – 9:30 AM</td>
<td style="padding:10px 14px;font-size:13px;font-family:'Segoe UI',Tahoma,sans-serif;background-color:#f8f9fa;vertical-align:top;">
<span style="font-weight:600;color:#1a1a1a;">Meeting Subject</span><br>
<span style="color:#888888;font-size:11px;">Attendee 1, Attendee 2</span>
</td>
</tr>
<tr><td colspan="2" style="height:4px;font-size:0;line-height:0;">&nbsp;</td></tr>
-->

<!-- CONFLICT meeting row template (yellow bg + badge):
<tr>
<td width="115" style="padding:10px 14px;font-size:13px;font-weight:700;color:#1a1a1a;white-space:nowrap;font-family:'Segoe UI',Tahoma,sans-serif;background-color:#fff8e1;vertical-align:top;">10:00 – 11:00 AM</td>
<td style="padding:10px 14px;font-size:13px;font-family:'Segoe UI',Tahoma,sans-serif;background-color:#fff8e1;vertical-align:top;">
<span style="font-weight:600;color:#1a1a1a;">Conflicting Meeting</span>
<span style="display:inline-block;background-color:#e65100;color:#ffffff;font-size:9px;font-weight:800;padding:2px 7px;margin-left:6px;letter-spacing:0.5px;text-transform:uppercase;font-family:'Segoe UI',Tahoma,sans-serif;">CONFLICT</span><br>
<span style="color:#888888;font-size:11px;">Attendee 1, Attendee 2</span>
</td>
</tr>
<tr><td colspan="2" style="height:4px;font-size:0;line-height:0;">&nbsp;</td></tr>
-->

<!-- FOCUS TIME / BLOCKED row template:
<tr>
<td width="115" style="padding:10px 14px;font-size:13px;font-weight:700;color:#1a1a1a;white-space:nowrap;font-family:'Segoe UI',Tahoma,sans-serif;background-color:#f8f9fa;vertical-align:top;">12:00 – 1:00 PM</td>
<td style="padding:10px 14px;font-size:13px;font-family:'Segoe UI',Tahoma,sans-serif;background-color:#f8f9fa;vertical-align:top;">
<span style="font-weight:600;color:#1a1a1a;">Focus Time</span>
<span style="display:inline-block;background-color:#78909c;color:#ffffff;font-size:9px;font-weight:800;padding:2px 7px;margin-left:6px;letter-spacing:0.5px;text-transform:uppercase;font-family:'Segoe UI',Tahoma,sans-serif;">BLOCKED</span>
</td>
</tr>
<tr><td colspan="2" style="height:4px;font-size:0;line-height:0;">&nbsp;</td></tr>
-->

<!-- CANCELLED row template:
<tr>
<td width="115" style="padding:10px 14px;font-size:13px;font-weight:700;color:#999999;white-space:nowrap;font-family:'Segoe UI',Tahoma,sans-serif;background-color:#f8f9fa;vertical-align:top;">2:00 – 3:00 PM</td>
<td style="padding:10px 14px;font-size:13px;font-family:'Segoe UI',Tahoma,sans-serif;background-color:#f8f9fa;vertical-align:top;">
<span style="font-weight:600;color:#999999;text-decoration:line-through;">Cancelled Meeting</span>
</td>
</tr>
<tr><td colspan="2" style="height:4px;font-size:0;line-height:0;">&nbsp;</td></tr>
-->

<!-- INSERT MEETING ROWS HERE -->

</table>

<!-- Conflict note (only if conflicts exist):
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" style="margin-top:8px;">
<tr><td style="font-size:12px;color:#e65100;padding:8px 12px;background-color:#fff8e1;border-left:3px solid #e65100;font-family:'Segoe UI',Tahoma,sans-serif;">
⚠️ You have [N] scheduling conflict(s). [Details]
</td></tr>
</table>
-->

</td></tr>

<!-- ============ 🎯 ACTION ITEMS ============ -->
<tr><td style="padding:24px 32px;border-top:1px solid #f0f0f0;">

<!-- Section header -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<tr>
<td style="font-size:20px;width:28px;vertical-align:middle;">🎯</td>
<td style="font-size:17px;font-weight:700;color:#1a1a1a;font-family:'Segoe UI',Tahoma,sans-serif;vertical-align:middle;">Action Items</td>
<td style="vertical-align:middle;padding-left:8px;">
<table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr>
<td bgcolor="#e8f0fe" style="background-color:#e8f0fe;color:#0078d4;font-size:11px;font-weight:700;padding:2px 8px;font-family:'Segoe UI',Tahoma,sans-serif;">[N] items</td>
</tr></table>
</td>
</tr>
</table>

<!-- Action items — order: critical, high, medium, low -->

<!-- CRITICAL action item template:
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" style="margin-top:10px;">
<tr>
<td width="4" bgcolor="#dc3545" style="background-color:#dc3545;"></td>
<td bgcolor="#fef2f2" style="background-color:#fef2f2;padding:12px 16px;font-family:'Segoe UI',Tahoma,sans-serif;">
<div style="font-size:9px;font-weight:800;text-transform:uppercase;letter-spacing:0.8px;color:#dc3545;margin-bottom:4px;">🔴 CRITICAL</div>
<div style="font-weight:700;font-size:14px;color:#1a1a1a;margin-bottom:2px;">[Action item title]</div>
<div style="font-size:11px;color:#999999;margin-bottom:4px;">Source: [Email/Teams] from [Person]</div>
<div style="font-size:13px;color:#555555;line-height:1.4;">[Description]</div>
</td>
</tr>
</table>
-->

<!-- HIGH action item template:
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" style="margin-top:10px;">
<tr>
<td width="4" bgcolor="#fd7e14" style="background-color:#fd7e14;"></td>
<td bgcolor="#fff7ed" style="background-color:#fff7ed;padding:12px 16px;font-family:'Segoe UI',Tahoma,sans-serif;">
<div style="font-size:9px;font-weight:800;text-transform:uppercase;letter-spacing:0.8px;color:#fd7e14;margin-bottom:4px;">🟠 HIGH</div>
<div style="font-weight:700;font-size:14px;color:#1a1a1a;margin-bottom:2px;">[Action item title]</div>
<div style="font-size:11px;color:#999999;margin-bottom:4px;">Source: [Email/Teams] from [Person]</div>
<div style="font-size:13px;color:#555555;line-height:1.4;">[Description]</div>
</td>
</tr>
</table>
-->

<!-- MEDIUM action item template:
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" style="margin-top:10px;">
<tr>
<td width="4" bgcolor="#ffc107" style="background-color:#ffc107;"></td>
<td bgcolor="#fffde7" style="background-color:#fffde7;padding:12px 16px;font-family:'Segoe UI',Tahoma,sans-serif;">
<div style="font-size:9px;font-weight:800;text-transform:uppercase;letter-spacing:0.8px;color:#f9a825;margin-bottom:4px;">🟡 MEDIUM</div>
<div style="font-weight:700;font-size:14px;color:#1a1a1a;margin-bottom:2px;">[Action item title]</div>
<div style="font-size:11px;color:#999999;margin-bottom:4px;">Source: [Email/Teams] from [Person]</div>
<div style="font-size:13px;color:#555555;line-height:1.4;">[Description]</div>
</td>
</tr>
</table>
-->

<!-- LOW action item template:
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" style="margin-top:10px;">
<tr>
<td width="4" bgcolor="#90a4ae" style="background-color:#90a4ae;"></td>
<td bgcolor="#f8f9fa" style="background-color:#f8f9fa;padding:12px 16px;font-family:'Segoe UI',Tahoma,sans-serif;">
<div style="font-size:9px;font-weight:800;text-transform:uppercase;letter-spacing:0.8px;color:#78909c;margin-bottom:4px;">⚪ LOW</div>
<div style="font-weight:700;font-size:14px;color:#1a1a1a;margin-bottom:2px;">[Action item title]</div>
<div style="font-size:11px;color:#999999;margin-bottom:4px;">Source: [Email/Teams] from [Person]</div>
<div style="font-size:13px;color:#555555;line-height:1.4;">[Description]</div>
</td>
</tr>
</table>
-->

<!-- INSERT ACTION ITEMS HERE -->

</td></tr>

<!-- ============ 🚩 FLAGGED EMAILS ============ -->
<tr><td style="padding:24px 32px;border-top:1px solid #f0f0f0;">

<!-- Section header -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<tr>
<td style="font-size:20px;width:28px;vertical-align:middle;">🚩</td>
<td style="font-size:17px;font-weight:700;color:#1a1a1a;font-family:'Segoe UI',Tahoma,sans-serif;vertical-align:middle;">Recent Flagged Emails</td>
</tr>
</table>

<!-- Flagged email template (only items from last 90 days):
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%" style="margin-top:12px;">
<tr><td style="padding:8px 0;border-bottom:1px solid #f0f0f0;font-size:13px;font-family:'Segoe UI',Tahoma,sans-serif;">
<strong style="color:#1a1a1a;">[Email subject]</strong><br>
<span style="color:#888888;font-size:12px;">From [Sender] · [Date]</span>
</td></tr>
</table>
-->

<!-- Or if no recent flagged emails:
<p style="font-size:13px;color:#888888;margin-top:12px;font-family:'Segoe UI',Tahoma,sans-serif;">No recently flagged emails.</p>
-->

<!-- INSERT FLAGGED ITEMS HERE -->

</td></tr>

<!-- ============ 📊 BY THE NUMBERS ============ -->
<tr><td style="padding:24px 32px;border-top:1px solid #f0f0f0;">

<!-- Section header -->
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
<tr>
<td style="font-size:20px;width:28px;vertical-align:middle;">📊</td>
<td style="font-size:17px;font-weight:700;color:#1a1a1a;font-family:'Segoe UI',Tahoma,sans-serif;vertical-align:middle;">By the Numbers</td>
</tr>
</table>

<!-- Stats grid as 2x2 table -->
<table role="presentation" cellpadding="0" cellspacing="12" border="0" width="100%" style="margin-top:12px;">
<tr>
<td width="50%" bgcolor="#f8f9fa" style="background-color:#f8f9fa;padding:16px;text-align:center;font-family:'Segoe UI',Tahoma,sans-serif;">
<div style="font-size:28px;font-weight:800;color:#0078d4;line-height:1;">[N]</div>
<div style="font-size:11px;color:#888888;margin-top:4px;text-transform:uppercase;letter-spacing:0.5px;">Meetings</div>
</td>
<td width="50%" bgcolor="#f8f9fa" style="background-color:#f8f9fa;padding:16px;text-align:center;font-family:'Segoe UI',Tahoma,sans-serif;">
<div style="font-size:28px;font-weight:800;color:#0078d4;line-height:1;">[N]</div>
<div style="font-size:11px;color:#888888;margin-top:4px;text-transform:uppercase;letter-spacing:0.5px;">Action Items</div>
</td>
</tr>
<tr>
<td width="50%" bgcolor="#f8f9fa" style="background-color:#f8f9fa;padding:16px;text-align:center;font-family:'Segoe UI',Tahoma,sans-serif;">
<!-- Use color:#e65100 instead of #0078d4 if conflicts > 0 -->
<div style="font-size:28px;font-weight:800;color:#0078d4;line-height:1;">[N]</div>
<div style="font-size:11px;color:#888888;margin-top:4px;text-transform:uppercase;letter-spacing:0.5px;">Conflicts</div>
</td>
<td width="50%" bgcolor="#f8f9fa" style="background-color:#f8f9fa;padding:16px;text-align:center;font-family:'Segoe UI',Tahoma,sans-serif;">
<div style="font-size:28px;font-weight:800;color:#0078d4;line-height:1;">[N]</div>
<div style="font-size:11px;color:#888888;margin-top:4px;text-transform:uppercase;letter-spacing:0.5px;">Flagged Emails</div>
</td>
</tr>
</table>

</td></tr>

<!-- FOOTER -->
<tr><td bgcolor="#f8f9fa" style="background-color:#f8f9fa;padding:20px 32px;text-align:center;font-size:11px;color:#aaaaaa;border-top:1px solid #f0f0f0;font-family:'Segoe UI',Tahoma,sans-serif;">
Generated by your Chief of Staff agent via Claude Code ✨
</td></tr>

</table>
<!-- End main container -->

</td></tr>
</table>
<!-- End outer wrapper -->

</body>
</html>
```

After sending, confirm: "Briefing sent to your inbox."
