### Look Inside your Container

Singularity Hub generates views for you to interactively explore the guts of your container, if you click the of the container.

[[https://github.com/singularityhub/singularityhub.github.io/blob/master/img/container-build.png]]

### See Your Builds

Singularity provides each container build with a details view that includes the build specification file, along with calculated metrics and renderings of the build process and container contents. You are allowed one private build, and can disable your Github pushes from building at any time with <button class="btn btn-xs btn-default" disabled="">Disable</button>.

[[https://github.com/singularityhub/singularityhub.github.io/blob/master/img/container-details.png]]

If the build was successful or errored with a log, it will be available for viewing:


[[https://github.com/singularityhub/singularityhub.github.io/blob/master/img/container-log.png]]

We calculate a similarity score for your container against all major operating systems.

[[https://github.com/singularityhub/singularityhub.github.io/blob/master/img/container-plots.png]]

We calculate a diff between the container and it's (estimated) base operating system, and from this generate a list of software and service tags to describe the container:


[[https://github.com/singularityhub/singularityhub.github.io/blob/master/img/container-tags.png]]

The container metadata also preserves the counts of files based on extension types:


[[https://github.com/singularityhub/singularityhub.github.io/blob/master/img/container-files.png]]

All of these functions are available for use on your local machine using our software [singularity-python](https://www.github.com/singularityware/singularity-python), and data is also available programatically via our [API](https://www.singularity-hub.org/api).

### Compare Containers

You can also select two containers, and generate those same views to show similarities and differences, and this is done by adding containers to your "Container Snackbox" with the buttons associated with containers around the site. The Snackbox will pop up automatically when you add containers to it, and is always available via the in the bottom left. Currently, Singularity Hub has functions that support comparison of two containers, which you can select from the Snackbox:


[[https://github.com/singularityhub/singularityhub.github.io/blob/master/img/container-snackbox.png]]
