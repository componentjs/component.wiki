## Why Github-style namespacing?

  Some may view this as a "bad" feature, however it comes with a few nice benefits. The
  first being that you automatically know where docs can be found because you know where
  the repository lives!

  Another benefit is that there is no name squatting, anyone can use whatever name the like.
  For example `component/dialog`, `visionmedia/dialog`, and `tootallnate/dialog` all use the
  name "dialog", however you could use all three as dependencies in various components within
  your application, and still `require('dialog')`.

## Why commonjs instead of AMD?

  Arguably both AMD and build steps are codesmell, however we're aiming to make the development experience a better one by helping to write cleaner modules. How these modules get loaded is purely an implementation detail. With the help of explicit dependencies listed in component.json there's nothing stoping components from being loaded async as needed, or choosing to do a single, or several file build, that choice is yours to make for your application's needs. Many AMD applications compile to single files for production anyway, as 300+ xhrs (at least today) would not be a great idea.

... TODO: more ...