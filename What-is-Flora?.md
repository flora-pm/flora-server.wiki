# What is Flora?

Flora is an unofficial alternative index for the Haskell ecosystem. It aims at providing a better experience when looking for packages in the ecosystem, and addressing long-standing shortcomings that the existing tooling have accumulated:

## Data storage
  * Using PostgreSQL instead of an in-memory data store
  * Less RAM-hungry than Hackage for similar workloads
  * Sustainable reverse-dependencies graph

## User Interface
  * Accessibility, especially through [ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
  * Responsive interface
  * Dark and Light modes

## Data model
  * Categories are curated to remove duplicates and redundancy
  * Namespaces, to avoid conflict for a name. When used in *read-only* copy of Hackage, two namespaces exist: `@haskell`, for core and boot libraries, and `@hackage` for the rest.

## And then…

Flora is not only built to replicate hackage.haskell.org, but also to be a stand-alone repository.  
By being built with 12-Factor principles and PaaS in mind, it is meant to be easy to deploy and monitor.

However, priority will be given to being a read-only alternative index of hackage.haskell.org first.