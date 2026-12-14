---
title: "Azure Outage: Storage Failure Hits Services in 37 Regions; Microsoft Points to a Recent Change"
description: "A Microsoft Azure Storage failure that began Sunday, Dec. 13, 2026, knocked out virtual machines, databases and other services in 37 regions. Microsoft found no evidence of a cyberattack."
pubDate: 2026-12-13
section: "tech"
tags: ["Microsoft", "Azure", "Cloud outage", "Cloud computing"]
featured: false
image: "/images/azure-outage-37-regions-storage-failure.jpg"
imageAlt: "Long green-and-white Microsoft data center buildings behind a black fence along a road under a cloudy sky"
imageCredit: "Hay Kranen / CC BY 4.0, via Wikimedia Commons (file photo: Microsoft data center in Middenmeer, the Netherlands)"
---

<video controls playsinline preload="metadata" src="/justincredibletech/videos/azure-outage-37-regions-storage-failure.mp4" poster="/justincredibletech/videos/azure-outage-37-regions-storage-failure.png" style="width:100%;max-width:420px;display:block;margin:0 auto 1.5rem;border-radius:12px;"></video>

A failure inside **Microsoft Azure Storage** knocked out a long list of cloud services around the world on **Sunday, Dec. 13, 2026**. Microsoft's status feed tagged the incident with **37 Azure regions** across North America, South America, Europe, Asia, Australia, the Middle East and Africa, according to [Microsoft's Azure status page](https://azure.status.microsoft/en-us/status) and reporting by [The Register](https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267).

## What broke

Microsoft says that starting at about **17:30 UTC (11:30 a.m. Central)**, "a subset of Azure Storage infrastructure across multiple regions" became unavailable. Because so much of Azure sits on top of that storage layer, the problem spread. Microsoft's impact statement named Virtual Machines, Virtual Machine Scale Sets, Key Vault, Azure SQL Database, App Service web apps, Container Registry and Azure Data Explorer, and the status page also flagged services such as Cosmos DB, Logic Apps and Service Bus. Customers saw timeouts, connection errors and resources that would not load.

The Register reported that at 22:00 UTC at least a dozen services were listed as inaccessible and that every Azure location outside China was affected.

## What Microsoft says caused it

According to Microsoft, a component called the **Host Agent (RDAgent)**, which manages the servers behind Azure Storage, was "unexpectedly terminating or failing to start," leaving those servers unhealthy and unable to handle storage requests. Engineers found "indications of memory corruption" in the agent.

Microsoft said its initial analysis found **no evidence of a cybersecurity event**. New server failures slowed after the company paused deployment activity, so Microsoft believes the failures "may be associated with a recent software or configuration change." It said it had not yet confirmed the specific change or the root cause.

## Recovery

Microsoft said it validated a fix that restores the Host Agent without rebooting servers and began rolling it out in parallel. In an update posted at 00:50 UTC on Dec. 14 (6:50 p.m. Central on Sunday), it reported "strong signs of recovery," with about half of impacted virtual machines recovered in the previous 45 minutes and steady improvement for SQL Database and MySQL. Some storage clusters still needed manual recovery. Earlier, Microsoft had cautioned that full recovery would take "at least three hours" and called that a preliminary estimate. Check [Azure status](https://azure.status.microsoft/en-us/status) for the latest.

## Why it matters

Most people never log in to Azure, but plenty of the apps, websites and work tools they use run on it. When a shared layer like storage fails, the trouble shows up far from Microsoft as slow logins, failed uploads or apps that just spin. Microsoft usually publishes a post-incident review after major outages, which should name the change behind this one.

More tech news on [JustinCredible Tech](/tech/).

**Sources:** [Microsoft Azure status](https://azure.status.microsoft/en-us/status), [The Register](https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267), [Fathom](https://www.fathom.news/azure-outage/)

**Did Sunday's outage hit any of your work apps? Tell me which ones on X.**
