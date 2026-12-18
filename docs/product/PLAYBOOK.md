# Playbook: five conversations (M2) and ten sites (M5)

Two jobs, about 2 to 4 hours a week for a month. Keep one spreadsheet with two tabs,
"Conversations" and "Sites", using the columns below.

## Job 1: five conversations

The aim is to learn, not to sell. You're checking whether app teams have a pinning or hijack
problem they care about.

### Step 1. Write a list of 15 names (one evening)

You need 15 to get 5 calls. Look in this order, because warm contacts answer far more often:

1. People you already know who work on a mobile app, an API, or security, at any company.
2. Their colleagues: ask the people in (1) "who looks after app security where you work?"
3. Local companies with an app: banks, payment and gaming companies, insurers, telecoms,
   government apps. Malta has many iGaming and fintech firms, and they care about interception.
4. LinkedIn: search "mobile security", "AppSec", "head of mobile" plus the company type, and look
   for people who are 1st or 2nd connections.

Spreadsheet columns: name, company, role, how you know them, date contacted, reply, call date,
notes, next step.

### Step 2. Send the message (copy, adjust the first line)

> Hi [name], hope you're well. I'm working on a research project at CLM Labs about certificate
> pinning in apps, specifically the outages when keys rotate and the risk from DNS or registrar
> hijacks. I'm not selling anything yet. I'd like to hear how your team handles it today. Would
> you have 20 minutes for a call in the next couple of weeks?

Send 5 a day for 3 days. If someone doesn't answer within a week, send one short follow-up
("Just bumping this in case it got buried"), then stop.

### Step 3. Have the call (20 to 30 minutes)

Use the questions in [CONVERSATIONS.md](CONVERSATIONS.md). Ask; don't explain KeyWitness until
the last 5 minutes. Then send them [ONE-PAGER.md](ONE-PAGER.md) (export it to PDF) if they're
interested. Ask at the end: "Who else should I talk to about this?"

### Step 4. Write notes the same day

Fill in the spreadsheet row: what they do today, what hurt, their objections, and whether they'd
try it on a staging domain. Paste the notes into a message to me; I'll keep them in the repo
without names unless you say otherwise.

### Step 5. Decide after five

The rule is in CONVERSATIONS.md: two real pains plus one trial offer means go, and I start the
app library.

## Job 2: ten sites

The aim is ten sites not run by CLM using KeyWitness on the public test log. Each owner needs
about 10 minutes on a Linux server they control.

### Who to ask

Anyone with their own Linux server and a domain: developer friends with a blog, small agencies,
open-source projects, local clubs or businesses whose site a friend manages. Sites behind
Cloudflare's proxy or on hosted platforms (Wix, Squarespace, shared hosting) won't work yet,
because the owner doesn't control the server's key. CLM sites only if you decide they may join.

### Step 1. Send the message

> Hi [name]. I'm testing a new way to protect websites from fake certificates (a research project
> at CLM Labs, open source). If you run your own Linux server, it takes about 10 minutes: install
> one package, add one DNS record, add two lines to your web server config. Nothing changes for
> your visitors, and you can remove it any time. Would you try it on one of your sites and tell
> me what was confusing? Guide: https://github.com/clm-mt/keywitness/blob/main/deploy/README.md

### Step 2. Tell them three things up front

1. It's a research prototype, and the identity they create stays in the public test log
   permanently (their domain name is public there).
2. They should keep the offline recovery kit that `init` writes somewhere safe.
3. To remove it: stop the agent and delete the two config lines. Browsers without KeyWitness never
   notice.

### Step 3. Track and check

Spreadsheet columns: owner, domain, date asked, date live, problems they hit.
To check a site is live, send me the domain, or open it in Firefox with the add-on and look for
the green shield.

### Step 4. When something confuses them

Write down their exact words and send them to me. Each problem becomes a fix in the guide or the
agent. That feedback is worth as much as the site itself.

### Goal and pace

Ask 20 people to get 10 sites. Three or four requests a week is enough; the first 3 sites usually
show the worst problems in the guide.
