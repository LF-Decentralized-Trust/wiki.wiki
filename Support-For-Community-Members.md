The LF Decentralized Trust staff provides a range of support to the maintainers, developers and other people involved in the community. This page details what is available to the people involved with the different projects and labs that we host.  If you're interested in what is available, you're welcome to host your code with us.

* [Learn how to host your code at LFDT Labs](https://lf-decentralized-trust-labs.github.io/)
* [Learn how to submit a project proposal](https://lf-decentralized-trust.github.io/project-proposals/)

# Project and Labs Services

This section provides details about what resources are available for maintainers of LFDT projects and labs.  If there are any questions about anything on the document or if you'd like to leverage any of these resources for your project or lab, feel free to leave a comment below or reach out to community-architects at lfdecentralized dot org.

| Service  | Lab | Incubating Project | Graduated Project
| ------------- | ------------- | ------------- | ------------- |
| **Infrastructure**  | 
| [Github repos](https://github.com/LF-Decentralized-Trust/)  | Yes | Yes | Yes |
| [Discord channel(s)](https://discord.lfdecentralizedtrust.org/) | Optional | Yes | Yes |
| [Calls on the community calendar](https://zoom-lfx.platform.linuxfoundation.org/meetings/lf-decentralized-trust?view=week) | Optional | Yes | Yes |
| [Mailing list](https://lists.lfdecentralizedtrust.org/) | No | Optional | Optional |
| Paid Tooling (see below for more) | Yes (with some restrictions at the discretion of LFDT staff) | Yes | Yes |
| **Marketing** |
| Access to LFDT's channels (social, newsletters, blogs, meetups, etc) | Yes (with some restrictions at the discretion of the Marketing lead) | Yes | Yes |
| Page on the LFDT website | No | Yes | Yes |
| Creation of an official project name and logo | No | Yes | Yes |
| Coordinate promotion of major project milestones and releases | No | Yes | Yes |
| Option to create a social media account | No | Yes | Yes |
| Priority placement on site and wiki | No | No | Yes |
| Swag (stickers, shirts and potentially other items with the project logo in the [LFDT store](https://store.lfdecentralizedtrust.org/)) | No | At the discretion of LFDT staff | Yes |
| **Engagement Activities** |
| [Able to take part in annual Mentorship program](https://lf-decentralized-trust-mentorships.github.io/mentorship-program/latest/) | Yes | Yes | Yes |
| [Able to take part in an online or in person meetup](https://www.meetup.com/pro/lfdt/) | Yes | Yes | Yes |
| [Able to take part in an online or in person workshop](https://github.com/LF-Decentralized-Trust/wiki/wiki/Workshops) | No | Yes | Yes |
| **Other** |
| [Eligible to be part of the Linux Foundation's training courses or certifications](https://www.lfdecentralizedtrust.org/learn/training) | No | No | At the discretion of staff |
| Security audits | No | Not usually (although this can be done at the discretion of staff) | Yes (at the discretion of Hyperledger staff) |

## Details about transition from Hyperledger to LFDT infrastructure

In 2024 the Hyperledger Foundation transitioned to become LF Decentralized Trust. As part of this change, we made a number of updates to the infrastructure we use to support the community.

* Github: We moved to a Github Enterprise plan that gave us more functionality and we also moved projects into their own Github organizations
* Community calls: We moved calls off of the groups.io based calendar and to the Linux Foundation's [Project Control Center tool](https://lfx.linuxfoundation.org/tools/pcc/) and this move also meant we changed the Zoom links used by all community calls so please make sure to update your calendar to the invites from the [LFDT calendar](https://zoom-lfx.platform.linuxfoundation.org/meetings/lf-decentralized-trust?view=week)
* Discord: The invitation link to join the LFDT Discord changed to https://discord.lfdecentralizedtrust.org/
* Mailing lists: We migrated our lists to a groups.io instance hosted on a lfdecentralized.org domain. Old hyperledger.org emails used to post to lists should still work and will forward messages to the appropriate LFDT list

# Funding Opportunities for Developers

LFDT does not provide funding for projects, but we do want to help developers identify funding opportunities that may support their efforts. This section contains links to potential funding opportunities that may be relevant to projects and labs in the community.  The Linux Foundation is not directly involved in or responsible for any of these programs.

* [Gitcoin Grants](https://grants.gitcoin.co/) – Gitcoin is focusing further on supporting Open Source Software, supporting both early stage and more mature builders across the Ethereum ecosystem.
* [GitHub Accelerator](https://accelerator.github.com/) - The future of open source depends on critical funding and curriculum to build durable and sustainable projects, GitHub Accelerator aims to propel new careers and companies for today and tomorrow by providing funding, mentorship, and support to help builders focus on their projects and take it to the next level.
* [GitHub Fund](https://docs.google.com/forms/d/e/1FAIpQLSds7V3j0GcAGtC5ThW15jB8wFGZNE1_o0YzuACl1XP1rXnGmQ/viewform) - Our investments will create new paths to grow open source companies and careers, and accelerate paradigm shifting technologies. We expect to invest somewhere between 8-10 innovative startups, on pace with last year, with a focus on AI, security, infrastructure, and DevOps. We are excited by the trends we are seeing with Generative AI, LLM, AI-powered developer tools, and security.
* [GitHub Sponsors ](https://github.com/sponsors)- Sponsor the open source software your team has built its business on. Fund the projects that make up your software supply chain to improve its performance, reliability, and stability.
* [Hedera Grants and Accelerators](https://hedera.com/ecosystem/grants-accelerators) – The Hedera ecosystem offers supportive grant programs and accelerators.
* [Interledger Foundation Grants](https://interledger.org/financial-services) – Interledger provides grant opportunities to help organizations join Interledger, the global payments network for inclusive digital financial service providers.
* [Project Catalyst](https://projectcatalyst.io/) – At the start of each funding round, the Cardano community proposes ideas that solve challenges within the blockchain ecosystem and the wider world. The community then evaluates and votes on which technical, business, creative, and community projects will receive funding.
* [Stellar Grants and Funding](https://stellar.org/grants-and-funding) – The Stellar Development Foundation offers grants and funding to projects building on and contributing to the growth of both the Stellar network and Soroban, Stellar’s native smart contracts platform.

# Paid Tooling Policy

LFDT provides a number of paid developer tools and services for projects.  Below, we list all of the ones that our projects currently use.  We have divided them up by tiers, which indicate the level of support (and the timeframe of support) that projects can expect from the HLF staff.  We emphasize that just because a tool or service is not on this list does not mean projects cannot use it; it just means that they will have to (mostly) support it themselves.

Our tool list is as follows:

**Recommended Tools**

In order to help projects that may be looking to get started with using tooling/services, we offer the following general recommendations.  They don't necessarily work for every project, but they should be optimal for most projects.

* Technical Documentation: use markdown, GitHub pages, and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).
* Informal documentation and details (e.g. meeting notes, meeting agendas, long-term planning documentation, etc.):  use the wiki (i.e. Confluence).
* CI: use GitHub Actions.  
* Artifact Storage: Use GitHub packages.
* Communication: Use Discord, unless it is blocked in your country.
* Bug tracking: Use GitHub Issues and GitHub Projects.

**Long-term Available to All Projects**

This describes things that we plan on using for the long term and have no plans to change.

* NPM
  * Why:  It's used by many projects.
* Discord
  * Why:  It's used by all projects, labs, members, and communities.  It also has fantastic support for people with disabilities.  We have switched our chat program twice in the history of the HLF (from Slack to Rocketchat to Discord) and Discord seems to be by far the most popular platform.  If you don't like Discord (and we know it's impossible to access in certain countries, where we have alternatives), we encourage you to communicate this with the TAC.
* Docker Hub 
  * Why: It's used by many projects.
* Groups.io
  * Why:  AKA lists.hyperledger.org, it is also used by pretty much everyone.

**Available to All Projects, Long-term Future in Question**

These are tools or services that we have no imminent plans to change, but would like to do so if something else came along that is better.  We explain our rationale below, as well as overall recommendations for alternatives.  We understand that folks might not want to switch if they are already using one of these tools or services, but we would strongly suggest using a recommended alternative if you are looking to begin using one of these.

* Artifactory for artifact storage
  * Recommendation:  use GitHub packages instead.
  * Why future in question:  it's quite expensive and difficult to manage.
* ReadTheDocs pro
  * Recommendation:  use GitHub pages.
  * Why future in question:  it's very difficult to manage and doesn't offer enough upside compared to just using GitHub pages..
* Confluence
  * Recommendation:  We don't have a current recommendation; this is more of a cautionary note–see below.
  * Why future in question:  due to licensing issues, the LF as a whole may move away from Confluence which would obviously affect us.  We just wanted to warn everyone that this might be a possibility.
* MKDOCS
  * Background:  Hyperledger sponsors [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), used by Besu, but available to all projects and labs.  
  * Recommendation: use "plain" markdown + Github pages.  We are aware that MKDOCS is essentially a markdown + Github pages solution with better looking output.  We don't want to explicitly discourage people from using this–if enough projects wanted to use it, we would probably be happy to support it long-term.
  * Why future in question:  not enough projects use it to justify the cost and management overhead.  This might make you more inclined to use it than some of the other things in this category, which is fine!

**Legacy**

We are supporting the projects that are currently using the tools but not rolling these out to new tools because there are better alternatives now.  Please don't start using these!

* JIRA
  * Current Situation: Almost no current projects use Jira.
  * Recommendation: Use Github issues.  We can offer help exporting Jira issues and importing them.
* Azure
  * Current Situation: Fabric still uses Azure, although in a very limited way.  
  * Recommendation: Use Github actions (GHA); GHA is on the path to obtaining feature parity with AZP and when this happens AZP will no longer be supported.

**Currently Unsupported/Unfunded**

* CircleCI
  * Recommendation:  Use GHA instead.  It is easier to manage and, in the vast majority of cases we have come across, substantially cheaper (yes Besu maintainers, we have seen your math!).
* MacStadium
  * Current Situation: We have one M1 mac, used primarily by Solang and Besu Native.
  * Recommendation: If you absolutely need it, please run it on your own hardware.
* ZenHub
  * Recommendation: We recommend using GitHub projects instead.
  * Current Situation: This is a free tool some projects choose to use but we don't offer support for it.  You should feel free to use it if you like, but the staff will unfortunately not have the bandwidth to help with any issues.

Finally we emphasize that this list does not cover security-related tools or services.