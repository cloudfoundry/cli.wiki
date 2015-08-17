Currently our CI has some issues:
  * Migration to Concourse has some issues to iron out with performance
  * Concourse config is on a branch of a Private repository
  * Private content (AWS keys) are not seperated from the CI code
  * Coupling and cohesion of CI code spread across three repos.
  * Have not retired GoCD

## The new plan for CI:
  * Remove GoCD
  * Implement concourse so that it can be reused by other developers (especially plug in developers)

## Actors (CRC Cards)

---

### Actor: github.com/cloudfoundry/cli/ci
#### Responsibilities:
 
  * Encapsulate running unit-tests in a dev-like workspace

#### Collaborators 
  
  * github.com/cloudfoundry/cli
--> nothing else! CLI repo should be a leaf node dependency for CI

---

### Actor: github.com/cloudfoundry/cli-concourse-ci

#### Responsibilities:
  * Encapsulates deployment configurations:
    * AWS formation
    * Bosh-init to deploy director
    * Concourse bosh manifest
  * Encapsulates GATS and CATS tests
  * Enables consumer to select secrets.
  * Encapsulates Concourse configuration

#### Collaborators:
  * Secrets
  * github.com/cloudfoundry/cli/ci

---

### Actor: secrets

#### Responsibilities:
  * Encapsulates private data
  * Encapsulates instance specific data
    * Bosh-init deployment metadata.




