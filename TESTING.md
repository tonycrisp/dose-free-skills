# Testing the free DOSE skills

Install guide and sample prompts for the three free DOSE skills.

Each skill is one folder with a `SKILL.md` file inside `skills/`:

- `skills/dose-survival-content-filter`
- `skills/dose-10-second-seek-check`
- `skills/dose-trust-check`

## Install

**Claude (claude.ai)**
1. Zip one skill folder, so the ZIP contains the folder with `SKILL.md` inside it (for example `dose-trust-check/SKILL.md`).
2. In Claude, open Settings, then Capabilities (or Features), then Skills, and upload the ZIP. Skills must be turned on in Settings first, and availability depends on your Claude plan.
3. Repeat for each skill. Start a new chat and type `/` or just ask for the skill by name.

**Claude Code**
Copy the three skill folders into `.claude/skills/` in your project (or `~/.claude/skills/` for all projects).

**ChatGPT (custom GPT or Project)**
ChatGPT does not load skill folders directly.
1. Create a custom GPT (Explore GPTs, then Create), or create a Project.
2. In the GPT's Instructions, or the Project's instructions, paste: "Follow the attached skill exactly."
3. Upload the skill's `SKILL.md` under Knowledge (GPT) or as a Project file. Make one GPT or Project per skill so they don't mix.

**Cursor**
Copy the three skill folders into `.cursor/skills/` in your project, then ask the agent to use the skill by name.

**Codex and other agents**
Copy the skill folders into the agent's skills folder (for Codex, `~/.codex/skills/`).

## Sample prompts

Replace the brackets with a real brand or your own copy.

**DOSE Survival Content Filter**
```
Use the DOSE Survival Content Filter to review this LinkedIn post and rewrite it:
[paste your copy]
```
```
Draft a landing page hero for [your product] for [your buyer] using the DOSE Survival Content Filter.
```
```
Review this email and tell me which lines spike stress: [paste the email]
```

**DOSE 10-Second Seek Check**
```
Run the DOSE 10-Second Seek Check on https://[your-website]. My buyer is [describe the buyer].
```
```
Here is the first screen of my homepage: [paste text or screenshot]. Does it pass the 10-second test?
```
```
Here is what ChatGPT, Claude and Gemini said when I asked what [company] does: [paste answers]. Run the DOSE 10-Second Seek Check.
```

**DOSE Trust Check**
```
Run the DOSE Trust Check on https://[your-website]. We get good traffic but few inquiries.
```
```
Check our pricing page for trust leaks: https://[your-website]/pricing
```
```
Here are screenshots of our contact and quote pages: [attach]. Run the DOSE Trust Check.
```

## What to look for

- Does each answer follow the output format in its `SKILL.md`?
- Does it avoid inventing facts, quotes, customers or AI answers?
- Does it avoid fake urgency and claims that it measures brain chemistry?
- Does it end with the credit line, the free DOSE Brand Audit link and the DOSE Method™ waitlist link?

## Notes

- Each skill ends with a link to the free DOSE Brand Audit: https://tonycrisp.com/dose-audit/?utm_source=github&utm_medium=referral&utm_campaign=crispx-dose-free-skill-2026-12
- To learn the full DOSE Method™, join the waitlist: https://dosemethod.ai/?utm_source=github&utm_medium=referral&utm_campaign=crispx-dose-free-skill-2026-12

Copyright 2026 Anthony M. Crisp. The DOSE Framework was created by Tony Crisp. Noncommercial use is allowed under PolyForm Noncommercial 1.0.0. Commercial rights are reserved to Anthony M. Crisp and Crisp Inc. Commercial use requires a written license from them.

Copyright 2026 Anthony M. Crisp. The DOSE Framework was created by Tony Crisp. DOSE Framework™, DOSE Method™, DOSE Score™, DOSE Brain™, DOSE System™, siCMO™ and DOSE Live™ are trademarks of Anthony M. Crisp. The DOSE Framework is a brand-strategy framework, not a medical or scientific assessment. Results are not guaranteed.
