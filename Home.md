# Greetings. Welcome to the real-world-react wiki!

Want to see it live? [Do so here!](https://cpilson-codercamps-real-world-react.stackblitz.io/) (Ported from around [[this commit|https://github.com/cpilson/CoderCamps-real_world_react/commit/414562a965e7bfe7fdc3d96ee4dd94479066d603]].)

(NB: clear local cache first; that site behaves a bit strangely. It also takes a long time to initially build the bundle.)

## Technologies utilized: 
- Build tool-chain: [ESLint](https://github.com/cpilson/CoderCamps-real_world_react/blob/00/.eslintrc), [Travis CI](https://github.com/cpilson/CoderCamps-real_world_react/blob/00/.travis.yml), NSP/Synk for vulnerability badges, CodeClimate for code coverage/maintainability badges.
- Mocha (in testing phase) (NB: if I decided to use Mocha, I'll have to `eject` this `create-react-app` created site first. The internal `test` script uses `Jest`.)
- React
- React Router
- Redux
- ~~Sass (for the [[Meow Mode|Feature-Meow_Mode]] slider)~~
- Webpack (implicit with `create-react-app`).

## Helper technologies and libraries utilized: 
- [[Filestack|Filestack]] ([[commit|https://github.com/cpilson/real-world-react/commit/a7ccb26b379332a5abe96f6b746f69ccb1ce9057]])
- [[react-toggle-button|https://github.com/gdowens/react-toggle-button]] for an improved [[MeowMode|Feature-Meow_Mode]]
 experience ([[commit|https://github.com/cpilson/CoderCamps-real_world_react/commit/945b94e8386634a4ea5fdfe5a962ae0180f69ce4]]).

## Features:
- Reading individual articles ([[commit|https://github.com/cpilson/real-world-react/commit/c29752168bc90c102079eea0d89043b2be3af350]])
- Editing of existing articles ([[commit|https://github.com/cpilson/real-world-react/commit/44b63e336136beb3f2b076a6b54223a13e3f7f35]])
- Profile view ([[commit|https://github.com/cpilson/real-world-react/commit/fd89fc5afe93b206886c83bcd6385ecd25068676]], with a [[hotfix|https://github.com/cpilson/real-world-react/commit/1962dc9293bac3d0ed119f5384c39e86222010a8]] if you're into edge-cases)
- Following other users ([[commit|https://github.com/cpilson/real-world-react/commit/383e14b10a8d4048d905090cdccb1d0895655cc7]])
- Some UI elements to display edited `article`s in the `ArticleList` component ([[commit|https://github.com/cpilson/real-world-react/commit/496477d918f3e10113a31ad70864b68b980389b9]])
- The ability to comment on other users' articles ([[commit|https://github.com/cpilson/real-world-react/commit/bd60957e430646d734010092927969afeab06f77]]), and the corresponding [[bugfix|https://github.com/cpilson/real-world-react/commit/d0c6de81c27cea8566a4c495203bd93dbd31dc86]].
- Favoriting of articles (almost) ([[commit|https://github.com/cpilson/real-world-react/commit/e8c469799c13a4bfbeb09463c25593592240cf78]])
- Comments have markdown support! ([[commit|https://github.com/cpilson/real-world-react/commit/15471ab9f5957a7549e0ec2d6d91bfa3638116c5]])


## Easter-Eggs:
- [[Meow Mode|Feature-Meow_Mode]] ([[commit|https://github.com/cpilson/real-world-react/commit/f907a2aa9d261ae04e284ef2990897e401d017ec]])
- Slider-switch for same. Yes. Really. It's a fairly significant feature, that brought its own significant issues. But worth it.