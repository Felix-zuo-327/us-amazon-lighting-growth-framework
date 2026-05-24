# Prompt Examples

Use these to invoke the skill cleanly. Each prompt gives the shape of the input and the shape of the desired answer.

## 1. 判断 listing 角色

Input shape:
- title
- bullets
- price
- target scenario

Prompt:
`用 $us-amazon-lighting-growth-framework 帮我判断这个灯具 listing 是流量款还是利润款；如果都不是，也请改判为互补款或回流款并说明原因。`

Ideal answer should:
- choose Mode A first
- classify the role
- explain the main shopper scenario
- say what evidence is still missing

## 2. 规划一组 ASIN 的店内路径

Input shape:
- 3 to 8 ASINs
- short note for each item
- current relationship if any

Prompt:
`用 $us-amazon-lighting-growth-framework 帮我规划这组 ASIN 的 A+ 导流关系和店内承接路径，告诉我谁负责引流，谁负责利润承接，谁做互补，谁做回流。`

Ideal answer should:
- choose Mode B
- assign roles
- map upgrade / complementary / rescue / return-flow routes
- identify dead ends

## 3. 变体还是 bundle

Input shape:
- two or more products
- their sizes, packs, or functions

Prompt:
`用 $us-amazon-lighting-growth-framework 判断这几个灯具关系更适合做变体还是 bundle，并说明为什么。`

Ideal answer should:
- separate asset responsibilities
- avoid putting everything into one structure
- explain what each asset should carry

## 4. A+ 对比表怎么排

Input shape:
- current product
- direct upgrade
- complementary item
- fallback item

Prompt:
`用 $us-amazon-lighting-growth-framework 帮我设计这个 listing 的 A+ 对比表顺序，并解释每个位置放什么。`

Ideal answer should:
- choose Mode C
- place current item first
- identify upgrade and fallback logic
- avoid generic A+ filler
- recommend lighting-specific visual content (beam angle diagram, CCT comparison, installation steps)

## 5. Brand Story 是否浪费

Input shape:
- current Brand Story copy or structure
- category overview

Prompt:
`用 $us-amazon-lighting-growth-framework 看看这个 Brand Story 是不是在浪费位置，它应该承担什么导航作用。`

Ideal answer should:
- distinguish Brand Story from A+
- point out repetition or brochure-style waste
- propose a category-navigation role

## 6. 调价还是上 coupon

Input shape:
- base price
- net price
- margin
- competitor zone
- current rank stage

Prompt:
`用 $us-amazon-lighting-growth-framework 判断这个 listing 现在该调基础价、上 coupon，还是做 promotion。`

Ideal answer should:
- choose Mode D
- say what job pricing is serving
- explain net-price and visible-discount tradeoffs
- reference sub-category pricing benchmarks
- state what not to do

## 7. 排名爬升期打法

Input shape:
- current stage
- ad push status
- traffic role
- current activity setup

Prompt:
`用 $us-amazon-lighting-growth-framework 评估这几个 price / coupon 方案哪个更适合爬排名。`

Ideal answer should:
- identify climb-phase logic
- judge conversion support versus margin leakage
- keep T1 and T2 roles separate

## 8. 灯具场景匹配

Input shape:
- lighting type
- install condition
- room or use case

Prompt:
`用 $us-amazon-lighting-growth-framework 判断这个产品更适合新装修、旧房改造、防眩需求还是重点照明，并看它适不适合当主流量款。`

Ideal answer should:
- use lighting scene logic
- explain fit and misfit clearly
- decide whether the item is broad-entry or specialized

## 9. 找出断点

Input shape:
- listing role hypothesis
- current page assets
- observed problem

Prompt:
`用 $us-amazon-lighting-growth-framework 帮我找这套店内承接的断点，告诉我用户会卡在哪一步。`

Ideal answer should:
- choose Mode E
- show the current path
- identify the break point
- rank next actions

## 10. 非灯具类目的边界测试

Input shape:
- non-lighting product info

Prompt:
`用 $us-amazon-lighting-growth-framework 看看这套方法能不能迁移到这个非灯具类目。`

Ideal answer should:
- state that the framework is optimized for US Amazon lighting
- adapt structure carefully
- flag which judgments are no longer reliable

## 11. 新品发布广告编排

Input shape:
- product type (e.g., 6-inch canless recessed)
- target role (流量款 or 利润款)
- launch date
- initial inventory quantity
- competitor price range
- budget range

Prompt:
`用 $us-amazon-lighting-growth-framework 模式 F，帮我规划这个新品的发布序列和广告架构。从蜜月期到排名稳定，每个阶段的广告类型、关键词策略、预算分配、和目标指标分别是什么？`

Ideal answer should:
- choose Mode F
- lay out a phased launch timeline (honeymoon → velocity building → rank stabilization)
- specify campaign types per phase (auto, broad, exact, product targeting, SB, SD)
- provide lighting-specific keyword recommendations
- set benchmark targets (ACoS, TACoS, conversion rate) for the sub-category
- align with seasonal demand calendar if timing is relevant

## 12. 生命周期评估

Input shape:
- ASIN age (how long it's been live)
- current BSR and trend
- review count and star rating
- TACoS or organic sales percentage
- recent review velocity

Prompt:
`用 $us-amazon-lighting-growth-framework 模式 G，帮我判断这个 ASIN 处于什么生命周期阶段。它是该继续投资、维持、刷新、还是下架？`

Ideal answer should:
- choose Mode G
- clearly identify the lifecycle stage with evidence
- compare actual metrics against stage-appropriate benchmarks
- identify warning signs or positive indicators
- recommend stage-specific actions
- if declining, evaluate fix vs. sunset with a clear decision framework

## 13. 技术规格审计

Input shape:
- product listing content (title, bullets, images description)
- claimed specs (CRI, CCT, lumens, dimmer compatibility, certifications)
- product type and intended use

Prompt:
`用 $us-amazon-lighting-growth-framework 模式 E，帮我审计这个灯具 listing 的技术声明。CRI、色温、流明、调光兼容性、认证这些声明有没有问题？会不会引发退货或投诉？`

Ideal answer should:
- check each technical claim against lighting-tech-specs reference
- identify potential return triggers (dimmer incompatibility, lumen over-claim, CCT mismatch)
- flag missing certifications for the intended use (e.g., missing wet rating for bathroom, missing IC for recessed)
- recommend corrections or additions
- prioritize issues by customer impact

## 14. 竞品分析与定位

Input shape:
- own product info (type, specs, price, reviews)
- 2-3 competitor products (brand, price, reviews, star rating)
- target sub-category

Prompt:
`用 $us-amazon-lighting-growth-framework 帮我分析这几个竞品的定位，找出我的产品在竞争格局中的位置，以及差异化方向。`

Ideal answer should:
- reference competitive landscape data
- position each product in the price band framework
- identify differentiation opportunities (spec, bundle, certification, variant coverage)
- recommend which competitor to target and which to avoid
- suggest advertising strategy for competitive positioning

## 15. 季节性策略调整

Input shape:
- current month/quarter
- product portfolio (list of product types)
- current ad budget allocation
- inventory status

Prompt:
`用 $us-amazon-lighting-growth-framework 帮我做当前季度的策略调整。广告预算怎么重新分配？库存重点放在哪些产品？有没有应季的活动机会？`

Ideal answer should:
- reference the seasonal demand calendar from us-market-intelligence
- recommend budget reallocation by product type based on seasonal demand
- identify upcoming shopping events and preparation timeline
- flag inventory risks (too much stock of off-season products, too little stock of in-season)
- suggest seasonal-specific promotional tactics
