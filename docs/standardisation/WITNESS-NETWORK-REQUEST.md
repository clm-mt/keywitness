# Request: add the KeyWitness test log to the witness-network.org staging list (roadmap M4)

Process (checked 2026-12-10, https://witness-network.org/participate/): a human operator emails
`participate@lists.witness-network.org`. The page says requests from AI agents may be ignored.
Discussion also happens in `#witness-network` (OFTC, matrix.org, transparency.dev Slack).
Lists: testing, staging (production not yet available). Format reference:
https://github.com/transparency-dev/witness-network/blob/main/log-list-format.md

## Email (send from your own address)

To: participate@lists.witness-network.org
Subject: Log list request (staging): clm.mt/keywitness/log/0

> Hi,
>
> I'd like to get our log onto the staging list, please.
>
> Origin line: clm.mt/keywitness/log/0
>
> Public key: clm.mt/keywitness/log/0+f265119b+AQOLP65YIwJiDz/lu3r/PxILbUOEGAYfBj/5bBHazExK
>
> Add-checkpoint rate: we send a request when the tree grows (new site registrations and key
> rotations, a handful a day at the moment) and otherwise refresh at most every 30 minutes. So
> roughly 100 requests a day at the very most.
>
> Log list: staging
>
> Contact: <your email address>, or issues at https://github.com/clm-mt/keywitness
>
> Some background, in case it helps. KeyWitness is a research project I run at CLM Labs
> (Apache-2.0). A website binds its TLS keys to a public identity, and clients only accept keys
> that identity has authorised. Our own witnesses replay and validate every entry, but they're all
> run by us, which is exactly the weakness I want to fix. With cosignatures from independent
> witnesses, no one (us included) could show different clients different histories.
>
> The log uses an RFC 6962/9162 Merkle tree, checkpoints follow tlog-checkpoint, and it talks to
> witnesses with tlog-witness. I tested the whole path against litewitness (torchwood v0.11.0)
> before writing to you. The current checkpoint is here:
> https://keywitness.clm.mt/log/v0/checkpoint.note
>
> It's a test log. I plan to keep it running through at least 2027, but while the protocol is
> still a draft I may have to reset it, and I'd give notice on this list first.
>
> Thanks,
> Marco Grima

Before sending, check two things in the email: the contact address (change it if you prefer a
different one) and the commitment to keep the log running through 2027 with notice before a reset.

## After it is listed (Claude)

1. Pick one or two staging witnesses that cosign the list (e.g. Geomys's Navigli,
   https://geomys.org/witness/navigli). Record each one's cosigner vkey (type 0x04) and submission
   URL.
2. Add them to `external_witnesses` in the public trust file and set `EXTERNAL_WITNESS_URLS` on the
   log, with `external_quorum` still 0. Check that `/log/v0/checkpoint.note` carries their
   cosignatures for a week.
3. Then set `external_quorum: 1` in the trust file and rebuild the browsers and the add-on
   (roadmap M4 exit).
