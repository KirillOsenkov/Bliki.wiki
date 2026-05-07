Open Source @ Microsoft — Talk Notes
====================================

1. A Brief History: Microsoft's First Open Source Product

   Rob Mensching's WiX Toolset (2004) is widely cited as the first Microsoft project released under an OSI-approved open source license, kicking off a long arc from "OSS-skeptical" to "OSS-first" Microsoft.
   https://wixtoolset.org/  |  https://robmensching.com/

2. Roslyn and the CodePlex Era

   When the .NET Compiler Platform ("Roslyn") went open source in 2014, it landed on CodePlex — Microsoft's now-retired OSS hosting site — and became a turning-point signal that the company was serious about OSS.
   https://github.com/dotnet/roslyn

3. Open Source Sustainability

   A hard truth of modern OSS: large corporations build on, profit from, and ship critical infrastructure powered by maintainers who often receive nothing in return. Sustainability is the defining problem of this decade in OSS.
   https://aaronstannard.com/sustainable-open-source-software/
   https://aaronstannard.com/next-decade-dotnet/

4. Maintainer Burnout

   Behind every "just open an issue" is a human, often unpaid, juggling a day job, a backlog, and entitled users. Burnout is the single biggest threat to the projects your stack depends on.
   https://aaronstannard.com/oss/

5. The Open Source Maintenance Fee

   Rob Mensching has proposed (and implemented) a "Maintenance Fee" model — a license addendum where commercial users pay a small fee to fund ongoing maintenance — as one practical answer to the sustainability problem.
   https://opensourcemaintenancefee.org/

6. SixLabors ImageSharp and the Split License Model

   ImageSharp is a critically important .NET imaging library that ships under a dual license: free for OSS and small businesses, commercial for everyone else. It's a real-world case study of a maintainer trying to stay in business without burning out — and a reminder that "free as in beer" isn't a sustainable default.
   https://github.com/SixLabors/ImageSharp  |  https://sixlabors.com/pricing/

7. GitHub Sponsors

   GitHub Sponsors lets individuals and companies fund maintainers directly, with no platform fees. As Microsoft engineers, you can sponsor people whose code you use every day.
   https://github.com/sponsors

8. Microsoft OSPO (Open Source Programs Office)

   The OSPO is your internal home base for everything OSS at Microsoft: policy, contribution approval, releasing projects, and tooling. Learn it early — it unblocks everything else.
   https://opensource.microsoft.com/  |  https://github.com/microsoft/opensource.microsoft.com

8.5. GitHub is a social network. Follow interesting or prominent developers, read your feed, see what people star or fork. Learn about new repos and what's out there. Star repos to bookmark them but also to boost them to others. Use insights to see contributors and history. Search issues before filing.

9. Link Your GitHub Account to Your microsoft.com Identity

   Connecting your personal GitHub account to your Microsoft identity (via repos.opensource.microsoft.com) is the prerequisite for contributing to Microsoft orgs, joining teams, and being recognized as an MS contributor.
   https://repos.opensource.microsoft.com/

10. Empowerment: Go Fix the Thing That's Blocking You

    When a dependency has a bug, you don't have to wait — you can read the code, file an issue, or send a PR. That mindset shift, from consumer to participant, is the single most valuable thing OSS teaches you.

11. Contributing Is More Than Shiny New Features

    Triaging issues, reproducing bugs, improving docs, writing tests, answering questions, reviewing PRs — these are often more valuable to a project than another feature, and a much better way in as a newcomer.

12. Open Means Open to the Past

    Your commits and PRs from years ago will still be there. It can be cringy to re-read — and that's the point: it's a public record of your growth and a reminder that you're never done learning.

13. OSS Sharpens the Skills That Matter in the AI Era

    As AI generates more of the raw code, the durable skills are the human ones: clear written communication, code review, scoping a change, submitting it well, and networking (the human kind, not TCP/UDP). OSS is the world's best gym for all of them.

14. OSS Is a Direct On-Ramp to InnerSource

    Most large enterprises — Microsoft included — run on InnerSource: the same workflows, etiquette, and tooling as OSS, just internal. Learning OSS collaboration first means you arrive on a product team already fluent.

15. Trust at a Distance

    OSS forces you to build trust with people you've never met, across time zones and cultures, using only your writing, your code, and your follow-through. Those reputation-building habits compound for an entire career.

16. Have a Passion Project — and Build It in the Open

    A side project that isn't your day job is almost therapeutic: it's a place to play, learn, and create on your own terms. Doing it in the open multiplies the upside — it can inspire others, attract collaborators, and quietly build a body of work that speaks for you.

17. The Microsoft Hackathon

    Every September, Microsoft runs its company-wide Hackathon week — one of the best on-ramps to find collaborators, ship something you care about, and turn a passion project into something with momentum (and sometimes a real product).
    https://news.microsoft.com/source/features/digital-transformation/the-worlds-largest-private-hackathon/

18. The Forge Landscape Is Bigger Than GitHub

    GitHub is the center of gravity, but it's worth knowing the neighborhood: GitLab, Bitbucket, Codeberg (https://codeberg.org), and newer decentralized forges like Tangled (https://tangled.sh — a git forge built on the AT Protocol that powers Bluesky).

19. Package Distribution Is Part of the Story Too

    Where code lives is only half of OSS; how it ships is the other half. Newer players like pkgstore.io (https://pkgstore.io) and SDKBin (https://sdkbin.com) are rethinking package hosting and monetization for sustainable OSS.

20. Further Reading — Aaron Stannard

    Three short, opinionated reads worth your time before (or after) the talk:
    - https://aaronstannard.com/oss/
    - https://aaronstannard.com/next-decade-dotnet/
    - https://aaronstannard.com/sustainable-open-source-software/

Closing thought
---------------
Open source is not just a license — it's a craft, a community, and a career accelerator. Show up, be useful, sponsor someone, and remember there's a human on the other end of every issue.