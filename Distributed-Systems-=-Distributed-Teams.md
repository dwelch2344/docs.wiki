_Sustainable Distributed Systems require horizontally scalable team structures_

# TL;DR

Traditional Enterprise software practices hamper both velocity and innovation due to bureaucracy and process-oriented burdens, often missing the sought after goal of stability and efficient reuse. Modern engineering has evolved to facilitate fast paced development with high quality standards. Our organization is in a position to capitalize on these modern practices, but it requires commitment to evolve throughout the entire organization –including upper level management. 

## It starts with the team

Historically, enterprises have approached software engineering with vertically structured management hierarchies and organization-wide standardization policies. The scars created between the .COM-Boom era and the early 20-teens forced management to tightly control standards, selectively choose technology and prefer safety over speed. In those days, one misstep could be fatal to even the largest technology-powered business. Innovation and developer happiness was a secondary concern, if a concern at all.

Today we still see the same team structure in even the most forward thinking organizations, despite partial adoption of modern practices. Engineers report to an engineering manager; Engineering managers report to a director; Directors report to an executive. If someone lower in the hierarchy identifies an inefficiency with current practices or a potential improvement, it's not uncommon said individual must climb several tiers of the hierarchy just to discuss the subject, let alone be permitted to pursue and address it.  

## Policies and Practices

Policies, practices and technology choices also still reflect the *old guard*'s mentality. Standards are researched and defined at a high level, technology stacks are chosen and required, and vendors are evaluated across broad feature matrices. All of this is done in an effort to be produce safe, schedule-friendly projections on the software roadmap. A purported by-product is the perceived benefits of waste-reduction through coordination of resources, better visibility across teams, and more effective engineering through standardization – but often times these are hardly realized and many argue that which is produced comes at too high a cost to velocity while said benefits are easily achievable through modern practices as well.

## The root of the problem

Ultimately, the industry is trending towards the belief that the solution to scaling and improving a software organization is the same as scaling and improving a software system: create a distributed and horizontally scalable solution. 

Rather than engineering to the lower common denominator by forcing dogmatic standards across the organization, break down the silos and barriers that hamper teams and productivity. Focus on building small, interchangeable teams that manage domain-oriented software services. Hire smart & capable professionals. Assign them to small teams to manage these domains. Develop a roadmap that will provide the value to the business, and then get out of their way. Track metrics to verify progress and weed out non-performers. And all along the way fail early-and-often in a graceful way. 

## Not just a pep talk

All of this sounds great conceptually, but the real question is _how_ do we action this transformation? How do we evolve our current personnel, technology investment, and organizational structure? Some might feel this is a daunting task – one that only the Bay-area players can afford. Luckily for us, we've already solved the most difficult challenge of laying the technological foundations; the rest is just "leaning-in" and accepting our fate. 

The execution of this comes down to identifying solutions at 3 levels:

1. Architecture & Components – Identify our domains and breakdown any silos
2. Policies & Specifications – Determine the "layers" at which the scope and scale of standardization should be applied 
3. Execution Strategies – Implement both the organization-specific deliverables and the industry best practices for each team & domain's unique requirements

## Actionable Items

* Specify the core requirements of engineering
  * Identify metrics: High-Availability, Quality, Resiliency, etc.
  * Document constraints: regional restrictions, regulatory challenges, etc.

* Define a high level `logical` and `physical` blueprint of the organization
  * Verify the major components are represented
  * Identify the natural boundaries that break down domains and teams
  * Provide a cohesive view of the product and team topology, allowing us to identify the *touch points* where standardization and integration make sense  

* Identify best practices and guidelines to follow
  * Avoid One-Size-Fits-All (OSFA) Engineering Practices
  * Define in terms of _interfaces_, allowing teams to provide their own _concrete_ implementations
  * Designate _champions_ to the various levels who can be the designated resource for questions of a certain discipline

* Empower our teams to produce results
  * Create guidelines across the organization as needed, drawing from the experience of other modern organizations
  * Define policies across the organization sparingly, and only from a conceptual standpoint at those natural boundaries previously identified
  * Review and replace any organizational constructs that unduly hamper

* Allow teams to execute 
  * Require teams to *lean in* to our new methodology. Make high velocity and reliable services every teams major priority, starting with an example team that can show the way. 
  * Define practices that allow us to measure productivity, efficacy, & risk from the onset of a project. This helps prevent slippage in any of those categories as projects grow and team members rotate in and out.  



# Policies & Practices 


### Team Structure

TODO: Identify the anti-pattern of top-down engineering culture. Abolish the silos of Architects, Ops, SET; replace with smaller cross-functional teams of experts. Include team image...
 
TODO: include a [SRE](https://en.wikipedia.org/wiki/Site_Reliability_Engineering#DevOps_vs_SRE) role, responsible for working with ops/devops but ingrained and beholden to the team w/ ~50% time being product dev. 

### API Design 

Contrary to popular belief, embracing the Bezos approach does not mean that all teams publish uniform APIs and resources. In fact, one can witness this working across Amazon's own services: each team, API and product has it's own unique flavor of doing things (or worse, several). While it can be somewhat cumbersome to a new consumer for an API, this byproduct of the "everything communicates via a externally publishable HTTP interface" actually shows an important facet that growing organizations often tend to miss: teams need to be able to grow at their own natural pace, based on the unique domains and challenges they face. 

As such, API design conventions should specifically *not* be defined at a macro / organizational level. There is no OSFA approach that will properly cover all use cases, nor is there one model of approaching API design (be it Rest, SOA, etc) that fully encompasses all the nuances that come with the evolution of software. Instead, we should strive to produce API guidelines and best practices, and funnel access to the _published_ (aka externally consumable) API contracts at designated interfaces. 

Over the years, our organization has seen [many](http://google.com) [different](http://google.com) [specifications](javascript:alert('Made you look')), none of which have stuck as "the one true way of designing APIs". It simply does not make sense to. Instead, our organization should adopt and publish guidelines that reflect other modern engineering practices we follow, and empower our teams to produce and consume these from each other.  


TODO: include links to Netflix, Mashape, etc. 


### Documentation

TODO: Identify documentation best practices, as well as where in our architecture they should be provided for consumers


### Messaging: Publishing domain data & Consuming secondary data

TODO: discuss messaging via streams (aka Kafka) and the challenges + solutions

TODO: Contrast _The Kreps Mandate_ (vs the Bezos Mandate)

### Deployment: Continuous, Safe and Responsive

TODO: Identify roadmap to adopting continuous development and deployment in existing projects. Contrast with organizations's previous issues with creating highly available software & show how we can approach the problem differently so as to proceed safely. 

TODO: Guidance around defining SLA, Risk Tolerance, Recovery Standards, etc



