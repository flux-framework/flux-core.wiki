* Ensure `README.md` is up-to-date w.r.t. dependencies and the example usages
* Run `src/test/relnotes.sh`, organize output into categories, and update `NEWS.md` with the release notes
* Submit a PR with the `README.md` and `NEWS.md` updates
* Once the PR is merged, create and push an annotated tag with the version number
  * For example: `git tag -a v0.11.0 -m "Tag v0.11.0" && git push origin v0.11.0`
* Once the Travis deploy pipeline has completed, ensure that the [GitHub releases page](https://github.com/flux-framework/flux-core/releases) and the [Docker Hub tags page](https://hub.docker.com/r/fluxrm/flux-core/tags) have been updated with the latest release
* Submit a PR to spack with the latest version and checksum
  * `spack checksum flux-core 0.11.0` will generate a checksum for you
* Build new RPMs for TOSS
  * See [confluence](https://lc.llnl.gov/confluence/display/TOSS/The+TOSS+3+Buildfarm) for more details