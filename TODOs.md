* Need to modify player movement with force, rather than directly setting velocity (since enemies can punch and affect you physically).

* Segregate animators from controller classes. Animator parameters should not act as class variables as it forces a 2 way dependency on the animator. (MAYBE won't do this?)

* Change jumping from  Key reference to use axis from input manager