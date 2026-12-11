---
layout: post
title: "Connecting to a WCF service: PHP, Node.js, and C#"
seo_title: "Connecting to a WCF service: PHP, Node.js, and C#"
description: "A 2018 integration note on which approach worked for one government WCF service."
date: 2018-12-03
permalink: /en/articles/wcf-integration-field-note/
lang: en
alt_url: /fa/articles/wcf-integration-field-note/
tags:
  - Software
  - Integration
---

We needed to connect our company’s servers to a WCF service run by a government organization. We first explored PHP and Node.js and tried libraries including `soap`, `strong-soap`, and `wcf`. None got us connected to this service. A C# client did.

We wanted to avoid running a separate Windows server, so we tried Mono and .NET Core as well. With the versions and environment we had at the time, neither could replace the Windows setup. We ended up running the integration as a Windows application.

The practical takeaway: prove the connection with a small client against the actual service before choosing where to run it. This is a report from one project in 2018, not a statement about what current versions support.

**Archive note:** Adapted from the recovered Persian post on Bayan. The date above is the original publication date.

[Original post on Bayan](https://mohammadghaheri.blog.ir/1397/09/12/%D8%A7%D8%AA%D8%B5%D8%A7%D9%84-%D8%A8%D9%87-%D9%88%D8%A8-%D8%B3%D8%B1%D9%88%DB%8C%D8%B3-wcf-%D8%A7%D8%B2-%D8%B7%D8%B1%DB%8C%D9%82-php-%DB%8C%D8%A7-nodejs) · [Archived blog home page](https://web.archive.org/web/20221120051722/https://mohammadghaheri.blog.ir/)
