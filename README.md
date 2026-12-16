## CleanBite fork note

This fork is kept by `andiekobbietks` as a reference copy for CleanBite prototype planning.

Planned role in this orchestration:
- This repo is the BigBlueButton open-source video meeting platform (server, web client, APIs). It is not an Odoo addon.
- Named BigBlueButton parts relevant to the demo plan: web meeting room/client, API (create/join/end meeting), checksum/shared secret authentication, moderator/attendee roles, and recordings/playback.
- In the CleanBite demo, Odoo handles waitlist, CRM, booking and calendar. Odoo Discuss is the first video option. BigBlueButton is the optional separate video service if needed later.
- If used, an Odoo BBB connector addon (chosen by Odoo version/licence) would call the BigBlueButton API; that integration code belongs in `andiekobbietks/cleanbite-odoo-addons`, not in this upstream fork.
- Synthetic data only in demos. No live patient data.

Upstream source and licence remain BigBlueButton's (LGPL-3.0).
BigBlueButton
=============
BigBlueButton is an open-source virtual classroom designed to help teachers teach and learners learn.  

BigBlueButton supports real-time sharing of audio, video, slides (with whiteboard annotations), chat, and the screen.  Instructors can engage remote students with polling, emojis, multi-user whiteboards, shared notes, and breakout rooms.  During the session, BigBlueButton generates analytics that are visible to moderators in the Learning Analytics Dashboard.

Presenters can record and playback content for later sharing with others.

We designed BigBlueButton for online learning, it can be used for many other applications as well.  The educational use cases for BigBlueButton are

  * Online tutoring (one-to-one)
  * Flipped classrooms (recording content ahead of your session)
  * Group collaboration (many-to-many)
  * Online classes (one-to-many)

The latest version is BigBlueButton 4.0.  You can install BigBlueButton it on Ubuntu 24.04 using [bbb-install.sh](https://github.com/bigbluebutton/bbb-install) within 30 minutes (or your money back 😉).

For full technical documentation of BigBlueButton -- including architecture, features, API, and GreenLight (the default front-end) -- see [https://docs.bigbluebutton.org/](https://docs.bigbluebutton.org/).

BigBlueButton and the BigBlueButton Logo are trademarks of [BigBlueButton Inc](https://bigbluebutton.org).
