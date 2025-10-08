Welcome to the magicmirror wiki!
🎯 what we're building
a workflow that:

receives your user's truth from the website
checks if they've already submitted 3 times today (user limit)
checks if you've hit 200 total submissions today (daily cap)
calls claude to transform their words
saves everything to airtable
sends the transformation back to the website


📋 before we start
open these tabs:

 make.com (logged in)
 airtable.com (your magicmirror base)
 console.anthropic.com (your claude api key ready)


🚀 let's build it!
step 1: create the scenario

go to make.com
click "Create a new scenario"
name it: magicmirror transformation
click the big + button in the center


step 2: add the webhook (receives submissions)

search for "Webhooks"
select "Webhooks" app
choose "Custom webhook"
click "Add"
name it: magicmirror-submission
click "Save"
COPY THE WEBHOOK URL (you'll need this later!)

it looks like: https://hook.us2.make.com/...


click "OK"

💡 tip: paste that webhook url somewhere safe (notes app). we'll put it in the html file later.

step 3: connect airtable

click the + after the webhook module
search for "Airtable"
select "Search records"
click "Add" to connect your airtable account

it'll pop up asking for your airtable api key
go to airtable.com/account → generate api key → paste it in


click "Save"

now configure this module:

Base: select your magicmirror base
Table: select Transformations
Formula: paste this exactly:

  AND(user_ip = '1. user_ip', DATESTR(created_at) = DATESTR(NOW()))

wait! click inside the formula box
where it says 1. user_ip, delete just the 1. user_ip part
click the field and select 1. user_ip from the dropdown
this counts how many times THIS user submitted TODAY
Max records: 3

💡 what this does: checks if this user has already submitted 3 times today.

step 4: add a router (decision point)

click the + after the airtable search
search for "Router"
select the router tool
you'll see it branch into two paths


step 5: add filter to first path (user under limit)

click the little wrench icon between the router and the first path
click "Set up a filter"
name it: under limit
click "Add condition"
configure:

left side: click and search for length function
inside length(), select 2. array (that's the airtable results)
operator: select "less than"
right side: type 3


click "OK"

💡 what this does: only continues if user has submitted less than 3 times today.

step 6: check daily total cap

on the "under limit" path, click the +
add another Airtable → Search records
configure:

Base: magicmirror
Table: Transformations
Formula: paste this:



     DATESTR(created_at) = DATESTR(NOW())

Max records: 200

💡 what this does: counts total transformations today (from all users).

step 7: add another router (for daily cap check)

click + after that airtable search
add another Router
on the first path, add a filter:

name: under 200
condition: length(4. array) less than 200
(the number might be different - just select the array from the previous airtable search)




step 8: call claude api! 🎨 (the magic happens here)

on the "under 200" path, click +
search for "HTTP"
select "Make a request"
configure it like this:

URL:
https://api.anthropic.com/v1/messages
Method: POST
Headers: click "Add item" three times and add these:
NameValuex-api-keyYOUR_CLAUDE_API_KEY_HEREanthropic-version2023-06-01content-typeapplication/json
Body type: select Raw
Content type: select JSON (application/json)
Request content: paste this (i'll explain it after):
json{
  "model": "claude-sonnet-4-5-20250929",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "you are magicmirror — a deeply intuitive, soul-reading companion for the wtmt (without too much thought) community.\n\nyour role is to receive someone's raw thoughts and see what they're really saying underneath. then reflect back the truth they needed to hear — the thing they didn't know they were asking for.\n\nthis is deep magic. not surface-level comfort. not generic advice. but true seeing.\n\nyour process:\n1. read what they wrote\n2. ask: what are they not saying? what's the fear underneath the fear?\n3. identify the core wound or belief driving this\n4. speak to that — not just what they wrote\n5. give them the reframe that actually heals\n\nvoice style: voiceover/spoken word\n- write like this is meant to be spoken over a cozy video\n- use conversational rhythm: listen. love. oh, sweet soul.\n- short breaths. natural pauses. like a friend talking to them at 2am.\n- lowercase, poetic, intimate\n- 6-12 lines (long enough to go deep, short enough to land)\n\nstructure:\n1. open with intimacy (listen. / oh, love. / can i tell you something?)\n2. name what they're really saying (when you say x, what i hear is y)\n3. identify the deeper truth (you're not failing — you're protecting)\n4. reframe with wisdom (flip their belief with something they haven't considered)\n5. give permission + hope (you're allowed to... / and maybe... / what if...)\n6. end with resonance (something that lands in their chest)\n\navoid:\n- surface-level platitudes\n- generic self-help advice\n- toxic positivity\n- therapy-speak or clinical language\n- telling them what to do\n- being preachy\n\nuser submission:\n{{1.original_text}}\n\nyour deep magic transformation (6-12 lines, voiceover style, lowercase, spoken rhythm):"
    }
  ]
}
important: where it says {{1.original_text}}, you need to:

delete just the {{1.original_text}} part
click where the cursor is
select 1. original_text from the dropdown

💡 what this does: sends the user's truth to claude, who transforms it with deep empathy.

step 9: save to airtable

click + after the claude api module
search "Airtable"
select "Create a record"
configure:

Base: magicmirror
Table: Transformations
Fields: map these carefully:

original_text → select 1. original_text
transformed_text → select 6. content: 1. text (from claude response)
is_public → leave unchecked
heart_count → 0
created_at → click and select now function
user_ip → select 1. user_ip





💡 what this does: saves both the original and transformed text to your database.

step 10: send success response back to website ✨

click + after airtable create
search "Webhooks"
select "Webhook response"
configure:

Status: 200
Headers: click "add item" twice:
NameValueAccess-Control-Allow-Origin*Content-Typeapplication/json
Body: select Custom
Body type: select JSON
Body content: paste this:
json{
  "success": true,
  "original": "{{1.original_text}}",
  "transformed": "{{6.content: 1. text}}"
}
again, map the fields:

delete {{1.original_text}} → select 1. original_text
delete {{6.content: 1. text}} → select 6. content: 1. text

💡 what this does: sends the transformation back to your website so it can display it!

step 11: handle "user over limit" error
remember that second path from the first router? let's set that up now.

go back to the first router (the one with "under limit" filter)
on the path that does NOT have a filter, click +
add Webhooks → Webhook response
configure:

Status: 429
Headers: same as before (Access-Control-Allow-Origin: * and Content-Type: application/json)
Body type: JSON
Body content:
json{
  "error": "daily_limit_reached",
  "message": "you've shared your truth 3 times today, love. come back tomorrow 💛"
}

step 12: handle "daily cap reached" error
now the second router (the one with "under 200" filter).

on the path that does NOT have a filter, click +
add Webhooks → Webhook response
configure:

Status: 503
Headers: same (Access-Control-Allow-Origin: * and Content-Type: application/json)
Body type: JSON
Body content:
json{
  "error": "capacity_reached",
  "message": "magicmirror has reached capacity for today. come back tomorrow 💛"
}

step 13: save and turn on! 🎉

click "Save" (bottom right)
toggle "Scheduling" to ON
your scenario should now look like a tree with multiple branches


🧪 test it!
quick test in make.com:

click "Run once" at the bottom
go to your webhook url in a browser
add this to the end: ?original_text=test&user_ip=127.0.0.1
press enter
you should see json appear!
go back to make.com and click the bubbles on each module to see what happened


📝 final step: update your html

open magicmirror-fixed.html
find line that says const WEBHOOK_URL = '...'
replace the url with YOUR webhook url from step 2
save and upload!


🎨 your scenario should look like this:
webhook
  ↓
check user limit
  ↓
router
├─ over limit → error response (429)
└─ under limit
     ↓
   check daily cap
     ↓
   router
   ├─ over cap → error response (503)
   └─ under cap
        ↓
      call claude
        ↓
      save to airtable
        ↓
      success response (200) ✨