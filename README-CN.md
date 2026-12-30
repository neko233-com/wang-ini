# wang-ini

[English](README.md) | 简体中文

有界严格 INI 方言：Parse 返回 Ok/Error/Sections，失败不返回部分分区。区分大小写键/分区，全行 ;/# 注释，key=value，可选匹配外引号，不进行转义展开。拒绝空显式分区、重复分区/键、非法命名、未闭合引号、裸 CR、NUL/控制字符及行注入。1MiB UTF-8 输入/输出、8192行及标量/行、256分区（含全局）、键/分区名256字符、4096总键。GetInt 检查十进制 int64（含符号最多20字符，允许前导零），缺失/无效/溢出时返回调用方 fallback；GetBool 明确支持 true/1/yes/on 与 false/0/no/off（不区分大小写）。所有者方法 doc.Set(section,key,value)->bool 替换旧不安全自由函数，预检后变更。StringifyChecked 返回 Ok/Text/Error，保留空格与原始引号，全局键在分区前；Stringify 失败/合法空文档均返回空。无环境变量、秘密解读或配置执行。

消费者依赖及 import 使用 Ini；发行包名、来源保持不变，锁定精确提交。main 0.2.0，旧标签不变。实际 CWANG=0 19f26890 严格检查及 4/4 VM 通过，无新增原生/跨平台证明。
