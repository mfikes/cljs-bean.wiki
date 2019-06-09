Welcome to the pinto wiki!

1. Update `CHANGELOG.md`
1. Make release on GitHub.
1. `clj -A:jar`
1. `clj -Srepro -Spom`
1. Edit the `pom.xml` to set the release version number.
1. `env CLOJARS_USERNAME=mfikes CLOJARS_PASSWORD=<clojars password> clj -A:deploy`