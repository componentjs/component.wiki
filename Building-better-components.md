# Retina support

  Any component that uses `Canvas` should utilize [autoscale-canvas](github.com/component/autoscale-canvas)
  for retina support without the user doing this manually. However if the _user_ is in charge of the canvas, and you are simply drawing to it, delegate this task to the user. An example of this is the canvas [progress indicator](https://github.com/component/progress) component.

# Modularity

  When an aspect of a component may be useful to others, consider writing _that_ as a component as well. For example both the popular "piecon" and "tinycon" favicon manipulation libraries have their own code for changing the favicon dynamically via canvas (and more specifically a data uri). I've re-written these libraries as [piecon](https://github.com/component/piecon) and [noticon](https://github.com/component/noticon), both sharing [favicon](https://github.com/component/favicon) to perform the change.