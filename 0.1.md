# The Current State of Compliance

## Two Years?

![2 Years](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/course-intro/course-intro-integrate-button.jpg)


## "These go to eleven"
![11](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/course-intro/course-intro-11.jpg)

How does compliance work in many organizations? From what I have seen, it might look something like this:

> Internal compliance is conducting an audit in three weeks, we need to make sure we are compliant with all of our internal policies.

A heroic effort then ensues of people discovering or creating documents and other artifacts that detail their policies, along with checklists stipulating that they have been executed against ”the software system”. This often includes signed approvals from bodies like Change Advisory Boards and such. If the scope of the audit is at the enterprise level, people might spend late nights and weekends preparing for the audit and running through mock Q&As. After the audit, the team receives a report based on a snapshot in time and—viewed through a cynical lens—people try to determine who was most at fault for any issues that arose.

Most of the typical activities involved in "compliance" are nothing more than what Jez Humble refers to as Risk Management Theatre: a mere spectacle that has very little to do with assessing or reducing actual risk. These activities often focus on human failure versus systems failure (aka: "someone to blame" without fixing the root cause of the problem). Moreover, the activities are focused on a single point in time—a single event—and do not consider the reality that software is a dynamic system.

# Challenges

* **Inability to Scale** – Inability to adapt to the speed of change at scale. In the cloud, large scale can be achieved instantly, and manual compliance cannot adapt to this type of scale.
* **Inability to Properly Assess** – Inability to quickly and accurately assess infrastructure state changes. Even before the cloud, infrastructure changes that might have violated an organization’s policies were regularly occurring without the knowledge of those who managed this infrastructure. With the ability to make changes through APIs via the cloud, these changes are can be exponential, which makes them extremely difficult to assess without a systematic and automated approach.
* **Compliance “Events”** – Monumental efforts to comply with internal and external audits. Martin Fowler is fond of saying that Continuous Integration makes integration a "nonevent". Without Continuous Compliance, audits and other reviews become an event that take up a lot of time and resources.
* **Manual Efforts** – Repeatedly performing the same manual efforts to achieve “compliance” with organizational policies. Without continuous compliance, your organization is always “noncompliant” because of the state of change and the inability to assess compliance without a fully automated approach.
* **Less Effective Feedback and Release Less Often** – Reduce product teams’ ability to increase the speed of change for their end users. Because compliance is performed manually, either fully or partially, there is often a separate event in the release lifecycle during which a person or team audits the software system. Since there is minimal integrity in a manual process, the results are suspect and often do not reduce risk. Even worse, because it takes so much time, teams will forego these checks thereby exposing them to greater risk. This approach reduces effective feedback from end users and increases risk when software systems are noncompliant with the organization’s policies.

## Continuous Delivery

[![](https://pmd-polly-1728-polly-files.s3.amazonaws.com/cd-assembly.png)](https://youtu.be/cmv8AH6P7c8)

One way to visualize Continuous Delivery is to imagine a factory assembly line where cross-functional engineers work on various parts of the software as it moves in its lifecycle.

In the past, teams delivered software only every few months or so, because of manual, error-prone processes. Often pieces of the delivery package went back and forth between teams separated by silos. This was a long, drawn-out, and expensive exercise, with the final package assembled at the 11th hour with teams vowing never to repeat it.

With Continuous Delivery, software can be delivered several times a day, once a week or as often as you want. It is always in a releasable state.

When compared to traditional delivery methods, Continuous Delivery offers two keys advantages. The first is that the software is always ready to release, meaning you do not stop and make a special effort to release the software. The second is that there are not any walls between the teams. Instead, there are autonomous teams made up of developers, testers, infrastructure, etc. all contributing to a single path to production.

Continuous Delivery is not exclusive to application developer changes. No matter whether it is a change to the infrastructure, data, or whatever, the entire package is built, tested, analyzed, and deployed. When it passes all these checks, it becomes a release candidate and could potentially be released to users, if the business chooses to do so.

When a problem is discovered, a quick feedback loop ensures that team members are notified that something is wrong and needs to be corrected, and the assembly line stops. This is when team members prioritize correcting the error and committing it so that it moves along in the path to production.

In summary, Continuous Delivery is concerned with all parts of the software system and how all team members work as part of this single path to production. This way, software gets to users quicker and in a more predictable manner.


