# SP仙友项目经历

整理日期：2026-10-30  
本人确认：基于项目已有框架，从零开发该客户端业务系统。  
关联：[项目经历总览](E:/git/Hero/ts_record/知识库/个人/项目经历/西游客户端项目/项目经历总览.md)。

## 业务内容与范围

本轮重点梳理 SP 仙友养成相关的链接、解除链接、属性展示和化圣流程。目录还包含铸魂相关展示界面。

工作区另有 `activity/SPXianYouRecruit` 招募活动及 `ActiveSpCardPart`。本人说“SP仙友”时是否包含该独立活动，尚未细分确认，因此没有把所有 SP 招募、活动战斗和商业化内容都归到本人职责中。

## 当前实现的组织方式

- `XianyouSpCardLinkInfoShow`：链接页显示、进入候选选择、监听卡牌更新。
- `XianyouLinkSelectCardPopup`：候选列表、阵营职业筛选、已链接对象提示及选择回传。
- `XianyouLinkSurePopup`：链接确认、规则说明、前后属性预览和提交。
- `XianyouCancelLinkPopup`：解除链接和解除前属性快照。
- `CardPart`：复用既有卡牌部件，增加链接、解链、服务端预览及化圣请求。
- `XianyouSpTool`、`HuaShengStageTool`：属性预览、星级上限和化圣阶段数据整理。

代码位置：

- [SP协议与预览结构](E:/trunk/proto/np_card_msg.proto:187)。
- [链接、解链、预览与化圣请求](E:/trunk/src/client/assets/script/net/part/CardPart.ts:368)。
- [链接相关共用工具](E:/trunk/src/client/assets/script/custom/tool/XianyouSpTool.ts:13)。

## 可展开的技术细节一：候选筛选与链接约束

选择界面复用公共角色筛选组件，以阵营和职业取得候选列表。已经被其他 SP 链接的对象仍可以出现在列表中，但用灰显和提示表达不可选择。打开界面时重置临时选择，确认或取消时处理对应选择状态。

链接页的红点也有专门的业务含义：已建立链接后，不应因为角色还可进行其他养成，就持续把“链接”页签显示为可操作。

这体现的是在既有卡牌体系上接入新规则，而不是重新实现整个卡牌管理、背包或战斗计算。

代码位置：

- [候选列表与选择约束](E:/trunk/src/client/assets/script/game/account/xianyou/spCard/XianyouLinkSelectCardPopup.ts:36)。
- [候选卡牌工具](E:/trunk/src/client/assets/script/custom/tool/XianYouTool.ts:747)。
- [链接页红点条件](E:/trunk/src/client/assets/script/game/account/xianyou/spCard/XianyouSpCardLinkInfoShow.ts:172)。

## 可展开的技术细节二：本地预览与服务器预览

链接后属性与等级、星级、觉醒资质、装备和专属规则有关。如果仅修改显示文字，星级与实际预览属性可能不一致；如果客户端完整重写服务端计算，又容易出现规则分叉。

当前实现包含两层：

1. 本地克隆 SP 卡牌，按候选角色和同步上限调整预览星级、相关配置、等级与突破等级，再计算展示属性。该过程不应污染真实卡牌对象。
2. 确认弹窗先显示本地预览，再请求服务端精确预览；收到成功结果后以服务器返回的等级、星级和属性刷新列表。装备转移、专属复用等以服务端规则为准。

这里适合说明预览响应速度与规则准确性的取舍。当前代码包含异步请求，并不意味着关闭窗口、重复打开、请求失败等边界均已证明没有问题，这些应结合真实验证再讲。

代码位置：

- [克隆卡牌及同步上限](E:/trunk/src/client/assets/script/custom/tool/XianyouSpTool.ts:25)。
- [服务端结果转展示列表](E:/trunk/src/client/assets/script/custom/tool/XianyouSpTool.ts:128)。
- [确认弹窗的两阶段预览](E:/trunk/src/client/assets/script/game/account/xianyou/spCard/XianyouLinkSurePopup.ts:75)。

## 可展开的技术细节三：前后对比不能依赖持续变化的对象

建立或解除链接后，卡牌及装备的数据推送可能先更新已有缓存。若成功弹窗到显示时才重新读取“操作前”的对象，就可能已经拿到新数据。

当前代码在请求前，把等级、星级及生命、攻击、防御等实际显示值转成独立文本数组 `beforeAttrs`，再传给后续结果弹窗。解除链接同样直接保存 SP 当前属性，不用普通仙友的星级反推旧状态。

这是“业务操作前快照”的具体案例。快照解决前后展示基准的问题，不能代替对操作是否真正成功、后续卡牌更新是否到齐的判定。

代码位置：

- [属性快照生成](E:/trunk/src/client/assets/script/custom/tool/XianyouSpTool.ts:76)。
- [链接前保存快照](E:/trunk/src/client/assets/script/game/account/xianyou/spCard/XianyouLinkSurePopup.ts:60)。
- [解除链接前保存快照](E:/trunk/src/client/assets/script/game/account/xianyou/spCard/XianyouCancelLinkPopup.ts:44)。

## 化圣相关的复用

`HuaShengStageTool` 将主角与 SP 配置转换为共用的阶段展示数据。化圣界面据卡牌类型调用不同请求，并用请求状态限制重复点击。可表达为“复用展示层，保留业务数据和请求差异”，不把两类角色的规则强行当成完全一致。

代码位置：

- [化圣阶段数据整理](E:/trunk/src/client/assets/script/game/account/xianyou/spCard/HuaShengStageTool.ts:18)。
- [化圣提交与请求状态](E:/trunk/src/client/assets/script/game/account/xianyou/spCard/XianYouHuaShengShow.ts:276)。

## 简历表述初稿

> 基于现有卡牌与养成框架，从零开发 SP仙友客户端功能，接入链接、解除链接和化圣等流程，处理候选筛选、养成条件和属性变化展示，通过操作前快照及服务端预览衔接前后属性对比。

## 面试讲述初稿

> SP仙友是接入已有卡牌体系的新养成功能。我会复用已有卡牌数据和公共界面组件，把新的链接规则组织在相应工具与业务界面中。属性预览先用本地克隆卡牌提供展示，再接服务端预览校准复杂规则；链接操作前另外保存旧属性，避免数据推送先更新卡牌，导致结果弹窗失去正确的前后对比。

该讲法按当前代码拟写，真实问题发生经过和本人具体方案取舍待补。

## 面试可能追问

- 克隆卡牌后，哪些配置、缓存和派生属性需要同步重算？
- 为什么装备与专属规则需要服务端预览？本地与服务端返回不同怎么办？
- 为什么保存显示值而不是保留原卡牌对象引用？
- 预览未返回时关闭或重开弹窗，旧结果如何处理？
- 主角与 SP 共用化圣界面时，哪些层可以共用，哪些规则需要保留差异？

## 尚待补充的实际结果

SP 招募活动是否属于本人负责、实际发布版本、曾出现过的属性不一致问题、验证记录和 AI 协助内容待确认。本轮没有运行验证，也未填写养成转化或付费效果数据。
