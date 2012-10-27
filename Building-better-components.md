
# Retina support

  Any component that uses `Canvas` should utilize [autoscale-canvas](github.com/component/autoscale-canvas)
  for retina support without the user doing this manually. However if the _user_ is in charge of the canvas, and you are simply drawing to it, delegate this task to the user. An example of this is the canvas [progress indicator](https://github.com/component/progress) component.