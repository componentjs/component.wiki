
## Why Github-style namespacing?

  Some may view this as a "bad" feature, however it comes with a few nice benefits. The
  first being that you automatically know where docs can be found because you know where
  the repository lives!

  Another benefit is that there is no name squatting, anyone can use whatever name the like.
  For example `component/dialog`, `visionmedia/dialog`, and `tootallnate/dialog` all use the
  name "dialog", however you could use all three as dependencies in various components within
  your application, and still `require('dialog')`.

... TODO: more ...