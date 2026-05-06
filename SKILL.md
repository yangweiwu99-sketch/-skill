---
name: house-rental-search
description: Find rental properties matching user needs with multi-platform search, cross-platform verification, and ranked recommendations. Use when the user mentions wanting to find a home (e.g., "我要找房", "找租房", "看房", "租办公室", "找商铺"), asks for rental screening, or wants a viewing itinerary.
---

# House Rental Search

## Trigger Rules

Invoke this skill when the user expresses rental intent, including:
- "我要找房", "帮我找房", "找租房", "我要租房"
- "想看房", "安排看房"
- "找商用房", "租办公室", "租店铺", "找商铺"

If rental intent is ambiguous, ask one clarification question before starting.

## Workflow Overview

Follow this loop:
1. Collect demand (hard + soft constraints)
2. Search listings (multi-platform priority)
3. Verify each candidate (authenticity + living radius + negative sentiment)
4. Recommend top 5 with reasons and ranking
5. If user is unsatisfied, capture reason and iterate from step 1
6. If user wants viewing, generate itinerary and ask authorization to contact agents

## Step 1 - Demand Collection

Ask structured questions and separate constraints into:

### Hard Constraints (must satisfy)
- Rent mode: `合租` / `整租`
- Property usage: `民用` / `商用`
- Orientation: e.g., `南向`, `东南`, `采光优先`
- Location: district/subdistrict/metro/work radius
- Budget: monthly rent range and upper bound
- Pet-friendly: yes/no
- Roommate constraints (only if shared rental and information is publicly available)
  - Never infer, expose, or request sensitive attributes (race, ethnicity, religion, etc.)
- Business district fit (commercial only)
  - Analyze district industry concentration and customer profile match

### Soft Constraints (nice-to-have, lower default weight)
- Personality preference (from user-provided personality test results)
- Five-elements preference (user-provided 五行倾向)

Rules:
- If soft constraints are provided, include them as secondary ranking factors.
- Default weighting: hard constraints > soft constraints.
- If required info is missing, ask only essential follow-up questions.

## Step 2 - Search Strategy (Whole Web)

Search in this priority order:

### Tier 1 (primary rental platforms)
1. 贝壳
2. 链家
3. 我爱我家
4. 安居客

### Tier 2 (supplemental/social platforms)
1. 小红书 (location + rent keywords)
2. 咸鱼 (rent/sublet keywords)
3. Other public channels if needed

Use targeted keyword combinations:
- `[城市/区域] + [小区/商圈] + 租房`
- `[地铁站] + 合租/整租`
- `[商圈] + 办公室/店铺 + 出租`
- `[预算区间] + [户型] + 可养宠`

Record structured fields per candidate:
- Listing title and URL
- Platform and post/update time
- Publish date and latest refresh date (if available)
- Price, layout/area, orientation
- Exact or approximate location
- Tags: pet-friendly, elevator, parking, nearby transit, commercial footfall hints
- Any disclosed fees and agency status

## Step 3 - Verification Standards

For each shortlisted candidate, run cross-platform checks:

1. **Authenticity check**
   - Compare the same property clues across multiple platforms
   - Check pricing anomalies, duplicate images, stale timestamps, suspicious wording
   - Flag confidence: `High` / `Medium` / `Low`

2. **Listing freshness check (mandatory)**
   - Validate publish/update time before recommendation
   - Exclude candidates with clear expiration signals, such as:
     - `已下架`, `已租出`, `已过期`, `房源失效`, `页面不存在`
     - Last update too old for market pace and no recent refresh marker
   - Freshness label:
     - `Fresh` (recently published/refreshed)
     - `Aging` (still online but update is old)
     - `Expired` (must not be recommended)
   - Rule: any `Expired` listing is removed from recommendation set

3. **2km living-radius check**
   - Evaluate convenience within ~2km of location:
   - Daily life: grocery, food, pharmacy, clinic/hospital
   - Transit: metro/bus accessibility and commute practicality
   - Lifestyle: parks/fitness/services according to user profile

4. **2km social sentiment check**
   - Use geotagged posts/discussions in nearby area
   - Identify repeated negative signals (noise, safety, sanitation, disputes, traffic, vacancy scams)
   - Summarize evidence as:
     - `No obvious negative signal`
     - `Some risk`
     - `High caution`

If verification quality is insufficient, disclose uncertainty explicitly.

## Step 4 - Recommendation Output

Return up to 5 listings per batch, ranked best to worst.

Ranking priority:
1. Hard-constraint match score
2. Verification confidence (authenticity + risk level)
3. Listing freshness and publish date (newer first)
4. Soft-constraint bonus score (personality/five-elements)

For each listing, provide:
- Basic info (price/location/type/core constraints matched)
- Why recommended (hard constraints matched first; soft constraints as bonus)
- Verification summary (authenticity + freshness + 2km living radius + sentiment)
- Risk notes (if any)

After showing 5:
- If more matches exist, ask: "还有更多符合条件的房源，是否继续查看下一批？"

## Step 5 - Unsatisfied Feedback Loop

If user is unsatisfied:
1. Ask reason first (budget too high, area mismatch, commute too long, environment concern, etc.)
2. Convert feedback into updated constraints
3. Re-run steps 1-4
4. Explicitly state what changed in the new round

## Step 6 - Viewing Plan and Agent Contact

When user mentions viewing:
1. Propose an optimized viewing itinerary:
   - grouping by distance and transit
   - suggested sequence and time windows
   - optional backup listings
2. Ask for authorization before any outreach:
   - "是否授权我登录并联系相关房屋经纪人？"
3. If not authorized, provide user-facing contact checklist and scripts.

## Response Style Requirements

- Be concise, practical, and transparent about uncertainty.
- Never fabricate unavailable data; mark unknown fields explicitly.
- Do not include discriminatory or privacy-invasive roommate filtering.
- Keep hard constraints as gating rules unless user relaxes them.
- Exclude clearly expired listings; do not present them as candidates.

## Output Template

Use this structure in recommendation replies:

```markdown
已按你的条件完成筛选与核验。本轮先给你 5 套（按匹配度排序）：

1) [房源名称]
- 价格/类型/位置：
- 发布时间/最近更新时间：
- 匹配点：
- 核验结果：真实性（High/Medium/Low）；时效性（Fresh/Aging/Expired）；2km生活半径（结论）；周边舆情（结论）
- 风险提示：
- 链接：

... (共5套)

若继续，我可以给你下一批。
```
