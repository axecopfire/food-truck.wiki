# Architectural Design Records (ADRs)

[ADRs](https://adr.github.io/) are documents that outline requirements and motivations for decisions.

For this initial MVP there aren't any great Architectural decisions. But I do want to outline some tradeoffs and generally discuss the reasons for the tech choices.

* React: I wanted to use React because if we're going to scale the frontend then it's important to use a common framework. React is a low opinionated frontend, which lends itself to getting apps up and running fast. React is definitely heavy handed for a project this small. However, if it's to scale then it's a good idea. The
* Next.js: I wanted a full-stack framework because I wanted to support adding a backend/api layer. It currently hides the key to the Bings map API. Another added benefit of Next.js is the rendering pipeline choices for SSR/SSG. For these reasons it puts it as a front runner in my mind for a fast up and running full stack framework ahead of Redwood.js, Blitz.js, and Remix.
* Typescript: I want to move fast to get an MVP out. I haven't successfully delivered any greenfield projects utilizing TDD. I constantly find myself having to refactor tests because features and architecture are much more free flow in the beginning. However, this is my first time trying to leverage types at the start of a project and I think it saved me debugging time in a few cases, which I'd say is value enough to be able to scale this solution.