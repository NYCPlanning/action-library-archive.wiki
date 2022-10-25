# Release v1.1 and v1.2 - which to use?
The only difference is which version of the [nycplanning/library](https://registry.hub.docker.com/r/nycplanning/library/tags) docker image is pulled down. 

v1.1 pulls down [ubuntu-latest](https://registry.hub.docker.com/layers/nycplanning/library/ubuntu-latest/images/sha256-a2ee12ac176adf679a5c79a5fd4a253f432db81b71787e615e0d74eb56c8a7f3?context=explore). 

v1.2 pulls down [ubuntu-staging](https://registry.hub.docker.com/layers/nycplanning/library/ubuntu-staging/images/sha256-5c0b5ece511f7d753c7ed7c81edec1909b90b0620c642397507ac6fdb221a59f?context=explore). 

Ideally the ubuntu-latest image was built on the main branch and has a stable version of data library, and the ubuntu-staging hosts a version of data library under active development. It's good practice to check that the image has the code you expect. Check the [Update data library image](https://github.com/NYCPlanning/db-data-library/actions/workflows/update_image.yml) workflow to see what version of data library lives on the image you're aiming at