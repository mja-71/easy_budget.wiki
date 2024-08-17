2 github actions allow to build the application:
- for debian/ubuntu 
- for windows  

They use 2 dockers images (registered on ghcr.io/mja-71), that contain the build environment.
Installation packagings are defined as artefact and added to the release.

The actions are trigger when a release branch is created (push from main branch).
