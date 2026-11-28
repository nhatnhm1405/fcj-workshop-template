---
title: "Blogs Posted"
date: 2026-11-08
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Technical articles by me and my teammates, recorded for team blog credit, published in [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1 - Load Balancing and Database Bottlenecks]({{< relref "3-blogsposted/3.1-blog1" >}})

**Published:** 8 November 2026 · [Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/posts/2325121871586105)

Why can a website remain slow behind an ALB with multiple healthy EC2 instances? This article uses a shared RDS database scenario to explain application capacity, connection pressure, health checks and metrics to inspect before scaling. The article page includes the diagram and publication screenshot.

### [Blog 2 - ALB Path-Based Routing]({{< relref "3-BlogsPosted/3.2-Blog2" >}})

**Author:** Nguyễn Huỳnh Minh Nhật · **Published:** 19 November 2026 · [Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611743370451)

This article examines routing product browsing and order creation to separate target groups with their own EC2 instances behind one ALB. It covers path-based routing, listener rule priority, independent capacity, shared database limits and a proposed metrics-based evaluation. The model is hypothetical, with no completed load-test results.

### [Blog 3 (Group blog) - Upload to S3 with Presigned URLs]({{< relref "3-BlogsPosted/3.3-Blog3" >}})

**Posted by:** KT Trang (teammate) · **Published:** 4 November 2026 · [Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/posts/2325113631586929)

A team blog explaining direct uploads to a private S3 bucket without sharing access keys with clients. It covers backend authorization, signing permissions, expiration, object keys, file-size restrictions and post-upload validation. The article page includes the upload-flow diagram and publication evidence.
