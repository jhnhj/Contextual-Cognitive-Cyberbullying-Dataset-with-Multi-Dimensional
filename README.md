# 3CD-MD · Single-event sample

This example shows how 3CD-MD links comments to authors, source posts and an event, while recording cognitive patterns separately from cyberbullying severity. It covers one discussion about a controversial wedding game. The full dataset is not included.

**Scope** — 5 posts, 30 comments, 34 author IDs and 9 reply links. The examples were selected to illustrate all seven cognitive patterns, comments with no annotated pattern and all three severity levels. They are unsuitable for estimating prevalence or reproducing the paper's benchmarks. Some comments contain offensive language.

**Text and labels** — Source posts are summarized and comments paraphrased in Chinese to reduce searchability. The evidence spans were adapted to the paraphrases. The categorical annotations, scores and severity labels come from the underlying records. The paraphrases have not been independently reannotated. IDs are local to this sample. Account names, biographies, precise dates, fine-grained locations and original event titles are omitted. Please do not attempt to identify participants or recover source posts.

## Files

All files are UTF-8 CSV with a byte order mark. Read IDs as strings. Empty cells are explained below.

| File | Contents |
| --- | --- |
| [post.csv](post.csv) | One row per source post. Post_ID identifies the post, Topic_id the event, Topic its generalized description, User_ID the author and Post_summary the summarized post. |
| [comment.csv](comment.csv) | One row per selected comment. Comment_ID identifies the comment, Post_ID links to its source post and User_ID identifies its author. Front_comment_id points to another Comment_ID on the same post. A blank means no parent comment was recorded. |
| [user.csv](user.csv) | One row per author appearing in either table. Post_count and Comment_count count only the selected records. |

## Author attributes

Each of the 34 authors matched exactly one profile by source user ID. The three CSV files share sample-local IDs. For example, join comment.csv to user.csv on User_ID to retrieve the comment author's attributes. Join comment.csv to post.csv on Post_ID for context. The User_ID in post.csv identifies the post author, who may differ from the commenter.

| Field | Meaning |
| --- | --- |
| User_ID | Local author ID, stable across the three tables. |
| Gender | Gender recorded in the source profile (女 (female) or 男 (male) in this sample). |
| Location | Broad region derived from profile location. 其他 means other. This is not the location of the event or comment. |
| Fans | Number of followers, shown as inclusive ranges or lower bounds (+). |
| Attention | Number of accounts followed, shown as inclusive ranges or lower bounds (+). |
| V | Verification status in the source profile (1 verified, 0 unverified). |
| Post_count | Number of selected posts by this author. |
| Comment_count | Number of selected comments by this author, including replies. |

The profile fields describe accounts and do not indicate intent. The public sample uses coarser values than the source records. Grouping reduces detail but does not guarantee anonymity. Ranges were widened and some values withheld for privacy. 已隐藏 indicates deliberate suppression. Each combination of the five displayed profile fields occurs at least twice. This check excludes IDs, activity counts, text and links, which can still distinguish authors.

## Reading the annotations

The column comment contains the paraphrased text. The cognitive field records the pattern and reason contains a corresponding substring. When cognitive is 无 (none), reason is blank. The seven categories are 标签化 (labeling), 黑白思维 (black-and-white thinking), 过度概括 (overgeneralization), 个人化归责 (personalization), 读心术 (mind reading), 占卜 (fortune telling) and 情绪化推理 (emotional reasoning).

The four attack attributes are standpoint (stance), attack_target (target), rhetorical (rhetorical form) and attack_comment (attack content). For attack_target, 无 means no attack target and 不明 means an unspecified target. Score is the sum of the four component weights. Neither cognitive nor reason contributes to the score.

| label | Severity | score | Examples in sample |
| --- | --- | --- | --- |
| 0 | Non-cyberbullying | ≤ 0 | 11 |
| 1 | Weak cyberbullying | 1–3 | 13 |
| 2 | Severe cyberbullying | ≥ 4 | 6 |

For example, C002 replies to C001. Both refer to P001. C013 illustrates a comment with a cognitive pattern and a severity label of 0. Reply links are included for structural illustration and were not used to determine the labels.

## 中文说明

本样例选取一起婚闹争议事件中的部分讨论，用于展示主体、客体与场景的关联方式。仅包含 5 条帖子摘要、30 条改写评论和 34 个样例作者编号，其中 9 条评论保留了回复关系。样例按标注覆盖范围选取，不能用于估计类别频率或复现论文实验。

帖子和评论均非逐字原文。认知类别、四维攻击属性、总分和严重程度沿用原始记录，证据片段随评论改写而调整，改写文本未经独立重新标注。用户表由本样例中实际出现的作者编号汇总生成，计数仅限样例。请勿尝试还原原帖或识别相关人员。

### 主体属性与关联方式

34 位作者均通过原始用户编号唯一匹配到一条用户资料。三个表沿用同一套样例编号。按 User_ID 连接评论表与用户表可获得评论者属性，按 Post_ID 连接评论表与帖子表可获得帖子背景。帖子表中的 User_ID 指发帖者，可能与评论者不同。

Gender 为资料登记性别，Location 为资料所在地所属大区，“其他”沿用原表分类。Fans 和 Attention 分别为粉丝数和关注数，采用不同宽度的区间，含两端数值，+ 表示大于或等于该数值。V 表示认证状态（1 已认证，0 未认证）。Post_count 和 Comment_count 仅统计样例内的发帖数与评论数，评论数包含回复。

账号属性不能用来推断攻击意图。地区泛化和数量分组降低了信息精度，仍无法保证匿名性。部分区间已合并，“已隐藏”表示为保护隐私而隐藏的值。五项资料属性的每种展示组合均至少出现两次。该检查未涵盖编号、参与次数、文本和关联关系，结合这些信息仍可能区分个别作者。
