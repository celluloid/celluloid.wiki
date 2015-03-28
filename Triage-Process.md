In an effort to release `1.0` more quickly and maintain it effectively going forward, we need a process to follow to know which issues ought to block movement forward, and which are in an unverified pending state.

### Steps for Issues

0. New issue [reported](https://github.com/celluloid/celluloid/issues/new).
  0. Reproduction not present: requested, and labeled `waiting/feedback`.
  0. Reproduction is present: labeled `reproducible`.
0. Assigned a milestone, or solved on the spot.
  0. Resolved in an isolated branch, or in a milestone branch.
  0. Pull Request reviewed and tested.
0. Fix merged into a release branch, or directly into master.

---

Most issues in the tracker are not getting to the second step, because they are in a `waiting/feedback` state, and so much time goes by waiting for a reproduction or feedback, that it becomes unclear if the issue is really still there.