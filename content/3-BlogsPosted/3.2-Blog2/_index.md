---
title: "Blog 2 - ALB Path-Based Routing"
date: 2026-11-19
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

### Publication Details

- **Author:** Nguyễn Huỳnh Minh Nhật (Facebook display name: Nhật Nguyễn).
- **Published:** 19 November 2026, at 9:10 p.m. as shown in the supplied screenshot.
- **Published in:** AWS Study Group VN on Facebook.
- **Original post:** [Read on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611743370451).

### Should Product Browsing and Order Placement Share a Backend Group During a Flash Sale?

*The previous article discussed a website that remained slow despite a load balancer and additional EC2 instances because the database was the bottleneck. This article considers another question: when many people join a flash sale, should browsing products and placing orders use the same backend group?*

**Scenario:** An online store launches a sale. Users browse products, refresh pages and place orders. Traffic increases, but the requests do different work. If both activities share a busy backend group, users who have already chosen an item may face delays when ordering. Could separating the two flows allow capacity to be allocated to each need?

Consider a hypothetical architecture with one Application Load Balancer (ALB) and two separate EC2 groups. The Catalog group handles product browsing; the Orders group handles creating and viewing orders. Each group has two EC2 instances in the diagram for illustration, rather than as a capacity estimate based on measured traffic.

{{< event-photo src="images/blogs/alb-path-routing/architecture.png" alt="One ALB routes product paths to a Catalog target group and order paths to an Orders target group, with two separate EC2 instances per group." caption="Hypothetical architecture with one ALB, two target groups and Catalog/Orders listener rules. Instance counts are illustrative." >}}

#### How Does One ALB Choose the Right Group?

ALB supports **path-based routing**. A request for `/products/123` can be sent to Catalog, while `/orders/create` goes to Orders. Users still access one website through one ALB, but their requests reach the appropriate backend group.

On the AWS Console, this is configured through **listener rules**. The HTTPS listener on port 443 receives requests. A `/products/*` condition forwards to the Catalog target group; `/orders/*` forwards to Orders. A target group is a group of backends that receive requests. ALB selects the group according to the matching rule, then distributes requests among that group's targets.

Rule priority determines evaluation order: smaller numbers are evaluated first. It does not make order requests execute faster than product-browsing requests. In this example, a default action can return 404 when no rule matches; a real application needs a default suitable for its other paths.

#### What Does Separation Offer?

If Catalog is busy because many users repeatedly browse products, EC2 capacity can be added to that group alone. With an additional Auto Scaling design, each functional group can have its own Auto Scaling group and policy. Creating two target groups does not make ALB automatically add instances.

Separation must also exist in the application. Registering the same EC2 instances running the full backend in both target groups still shares the same processing resources. In this model, the groups have separate EC2 instances and applications that handle their respective paths. Changing listener rules alone does not split a backend into independent components.

Separate groups do not guarantee successful purchases during a flash sale. If they share an overloaded database or another service, they may still affect each other. Inventory checks and duplicate-order prevention when users retry also require application and data-layer handling.

More backend groups mean more deployments, configuration and resources to manage. For a small website without a demonstrated capacity problem, splitting too early may increase operational complexity without a corresponding benefit.

#### How Would I Evaluate It?

I would try two workloads: increase product-browsing requests first, then keep that load while adding order-creation requests. Compare `TargetResponseTime` and `HTTPCode_Target_5XX_Count` per target group alongside application logs and successful order counts.

This is a proposed validation approach. The article analyzes a hypothetical model and does not report completed load-test results.

ALB can direct different kinds of requests to suitable backend groups. When and how far to separate them still depends on application behavior and the actual problem. If a website slows down at peak time, would you add capacity to the entire backend or first identify which function generates most of the load?

### References

- [Listener rules for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html)
- [Condition types for listener rules: Path conditions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html#path-conditions)
- [CloudWatch metrics for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [Use Elastic Load Balancing with EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html)

### Publication Evidence

{{< event-photo src="images/blogs/alb-path-routing/facebook-publication.png" alt="Nhật Nguyễn's AWS Study Group VN post, dated November 19 at 9:10 p.m." caption="Author-supplied screenshot of the published Blog 2 post in AWS Study Group VN." >}}
