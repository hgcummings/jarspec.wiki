Assuming you're working against x.y.0-SNAPSHOT

* Commit all changes
* Update working version to release version:
  * Change POM version from x.y.0-SNAPSHOT to x.y.0
  * Change JARSPEC_VERSION env variable in .travis.yml from x.y.0-SNAPSHOT to x.y.0
  * Change release version in Readme from x.(y-1).0 to x.y.0
* Perform the release
  * Make sure you have OSSRH credentials in maven settings
  * Make sure you have a key pair for gpg to use, with the [public key pushed to OpenPGP keyservers](http://stackoverflow.com/questions/19462617/no-public-key-key-with-id-xxxxx-was-not-able-to-be-located-oss-sonatype-org/19463607)
  * `mvn clean deploy -P release`
* Commit and tag the released code
* Update working version
  * Change POM version from x.y.0 to x.(y+1).0-SNAPSHOT
  * Change JARSPEC_VERSION env variable in .travis.yml from x.y.0 to x.(y+1).0-SNAPSHOT
  * Change site links in readme from x.y.0 to x.(y+1).0-SNAPSHOT