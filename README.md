# Call to Wrap

A phone page for production assistants. It catches requests before they get lost, shows what still has to be arranged for the shoot day, and hands open work to the next shift.

| Requests | Set day | Trip | Handover |
|---|---|---|---|
| ![Requests page](images/requests.png) | ![Set day page](images/day.png) | ![Trip page](images/trip.png) | ![Handover page](images/handover.png) |

## Why I made it

I worked in-house and on set for a production company. The office worked 9 to 5, but the set could be shooting at night. On the busiest days, walkie-talkies, NDAs, daily insurance, catering numbers, transport and the ambulance all had to be right at the same time, while new requests kept coming in.

## What it does

- **Requests:** save what is needed, who asked, where and by when. Focus on high priority, time-sensitive or long-term problems.
- **Set day:** see in red what is not arranged yet: ambulance, NDAs, insurance, meals, transport or walkie-talkies.
- **Trip:** group errands by place, keep receipts and see how much cash is left.
- **Handover:** create one message for the group chat. The next person can read it, or paste it into their own Call to Wrap to take over the open requests.

## Privacy and security

- Your list is encrypted in your browser with your password (AES-256-GCM, with a key made from the password by PBKDF2). It locks after 5 minutes without use.
- There is no account, server or tracking. The page's own rules block connections to other sites.
- Names are left out of the handover message unless you turn them on.
- A forgotten password cannot be recovered.
- It cannot protect a list that is left unlocked, an infected phone, or anything copied into a chat.

This is a prototype. It has not had an independent security review, so please use invented names. A production should approve it before anyone's real details go in.

## Try it

Open [the live page](https://defne-gvl.github.io/call-to-wrap/) on your phone, or download `index.html` and open it in a browser. It opens with an example day, and nothing is saved until you choose a password.

## Next

I would like to test it with production assistants. The question I want to ask them: what was the last request you forgot or did twice, and how did it reach you?

Made by [Defne Güveli](https://www.linkedin.com/in/defne-g%C3%BCveli-295527239)

The title font is Courier Prime, used under the [SIL Open Font License](fonts/courier-prime-license.txt).
