# CS-230-Operating-Platforms
CS 230 Operating Platforms - Software Design Document for The Gaming Room

# CS-230 Operating Platforms
## Software Design Document for The Gaming Room

### About This Project
This repository contains the software design document developed for The Gaming Room as part of CS-230 Operating Platforms at SNHU. The document outlines the architecture, platform evaluation, and technical recommendations for expanding the Draw It or Lose It game application from Android to multiple operating platforms.

---

### Reflection

**Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?**

The Gaming Room is a game development company that wanted to expand their existing Android game, Draw It or Lose It, into a web-based application that could run on multiple operating platforms including Windows, Mac, Linux, and mobile devices. The game is a team-based drawing and guessing game where stock images are rendered progressively as clues. They needed a software design that ensured only one active game instance existed at a time, enforced unique game and team names, and supported multiple simultaneous teams and players across all platforms.

**What did you do particularly well in developing this documentation?**

I think the platform evaluation table was the strongest part of the documentation. Breaking down each platform across server side, client side, and development tools gave a clear and organized comparison that would be genuinely useful to a client making a business decision. The recommendations section also came together well, particularly the analogies used to explain memory management and storage, which made technical concepts accessible without losing accuracy.

**What about the process of working through a design document did you find helpful when developing the code?**

Working through the design document first helped clarify the requirements before writing any code. Understanding the Singleton and Iterator patterns conceptually through the document made it much easier to implement them in Java afterward. The design constraints section was especially useful because it forced me to think through edge cases like duplicate game names and memory management before they became coding problems.

**If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?**

I would expand the System Architecture View section, which was left as a placeholder throughout the course. A proper network topology diagram showing how the client devices, REST API, server, and database all connect would make the document more complete and professional. This would give a clearer visual picture of the distributed architecture to both the client and the development team.

**How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?**

The Gaming Room's needs were interpreted through both their business requirements, such as cross-platform accessibility and unique game names, and their technical requirements, such as the single-instance constraint. These needs directly shaped design decisions like choosing Java for platform independence, the Singleton pattern for memory management, and Linux for server hosting. Considering user needs from the start is critical because a technically sound application that does not meet the client's actual goals is ultimately a failure. Design decisions made without the user in mind often result in expensive rework later.

**How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?**

The approach taken was to start with requirements gathering, then move into design constraints, domain modeling with UML diagrams, platform evaluation, and finally architectural recommendations. In the future I would continue using this structured approach and would add more thorough prototyping earlier in the process, such as running the REST API and testing authentication before finalizing the design document. Using established design patterns like Singleton, Iterator, and MVC from the beginning also helped keep the architecture organized and maintainable.

---

*AI Usage: Generative AI tools, specifically Claude by Anthropic, were used to assist in organizing and refining content throughout this course. All core ideas, analogies, and reasoning were developed by the author.*
