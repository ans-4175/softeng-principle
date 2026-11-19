# Sources

## Structure
- Modelled on ans-4175/interaction-design-skills (MIT): three modes, situation → principle routing, finding format, progressive disclosure, misuse sections.
- Adapted from addyosmani/agent-skills (MIT, © 2025 Addy Osmani): Hyrum's Law and One-Version Rule framing, Chesterton's Fence and Rule of 500, change sizing, review comment labels (Nit/Optional/FYI), confirm-before-reporting and pre-existing vs. regression labelling, the three-tier security boundary, expand/contract, anti-rationalisation and "don't silence checks" rules. License text in `LICENSE-agent-skills`.
- Verification loop adapted from Addy Osmani, *Agentic Verification* (Elevate, Oct 2026): https://addyo.substack.com/p/agentic-verification

## Laws and design
- Brooks, *The Mythical Man-Month* and *No Silver Bullet* (1986)
- Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules" (1972)
- Ousterhout, *A Philosophy of Software Design* (red flags, deep modules, define errors out of existence)
- Fowler, *Refactoring* (code smells); Metz, "The Wrong Abstraction"
- Hunt & Thomas, *The Pragmatic Programmer* (DRY)
- Spolsky, "The Law of Leaky Abstractions"; Kernighan & Plauger, *The Elements of Programming Style*
- Wright, Hyrum's Law (hyrumslaw.com); Winters, Manshreck & Wright, *Software Engineering at Google*
- Lehman, laws of software evolution; Gall, *Systemantics*
- Conway, "How Do Committees Invent?" (1968); Skelton & Pais, *Team Topologies*
- Collected catalogues used for coverage checks: dwmkerr/hacker-laws; lawsofsoftwareengineering.com

## Distributed systems and performance
- Deutsch & Gosling, Fallacies of Distributed Computing
- Brewer (CAP); Abadi, "Consistency Tradeoffs in Modern Distributed Database System Design" (PACELC)
- Kleppmann, *Designing Data-Intensive Applications*
- Dean & Barroso, "The Tail at Scale" (CACM, 2013)
- Little's Law; Kingman's formula; Amdahl (1967); Gustafson (1988)
- Knuth, "Structured Programming with go to Statements" (1974), full premature-optimisation quote
- Nygard, *Release It!* (stability patterns and antipatterns)
- IAB RFC 9413, *Maintaining Robust Protocols* (2023), on Postel's principle

## Reliability, operations, delivery
- Beyer et al., *Site Reliability Engineering* (Google): embracing risk, SLOs, toil, monitoring, simplicity, release engineering — https://sre.google/sre-book/part-II-principles/
- Cook, *How Complex Systems Fail* — https://how.complexsystems.fail/
- Forsgren, Humble & Kim, *Accelerate*; DORA software delivery metrics (five metrics) — https://dora.dev/guides/dora-metrics/
- Kim, The Three Ways — https://itrevolution.com/articles/the-three-ways-principles-underpinning-devops/
- Humble & Farley, *Continuous Delivery*; Goldratt, *The Goal* (Theory of Constraints)
- Gregg, USE method; Wilkie, RED method
- Dekker, *Just Culture*; Westrum, typology of organisational culture
- Wiggins, The Twelve-Factor App
- McKinley, "Choose Boring Technology"

## Security
- Saltzer & Schroeder, "The Protection of Information in Computer Systems" (1975)
- Kerckhoffs's principle; Microsoft STRIDE
- OWASP Top 10:2025 — https://top10.owasp.org/2025/en/
- OWASP Mobile Top 10 (2024) — https://owasp.org/www-project-mobile-top-10/2023-risks/
- OWASP ASVS; OWASP MASVS — https://mas.owasp.org/MASVS/

## Mobile
- Android Developers: Guide to app architecture; Offline-first; Slow rendering (16ms / 700ms / 5s) — https://developer.android.com/topic/performance/issues/render
- Android vitals core vitals and bad behaviour thresholds — https://developer.android.com/topic/performance/vitals
- Apple App Store Connect: phased release — https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases/
- Apple Human Interface Guidelines; Material Design

Platform thresholds were checked against the official pages in November 2026. They change; re-check before citing in a decision.
