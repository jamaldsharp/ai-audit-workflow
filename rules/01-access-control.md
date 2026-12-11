# Missing Access Control

**Severity**: High
**CWE**: CWE-284
**SWC**: SWC-105

## 检测模式

external 或 public 函数修改关键状态变量，但未校验调用者身份。

## 漏洞示例

function setPrice(uint256 newPrice) external {
    price = newPrice;
}

## 修复方案

function setPrice(uint256 newPrice) external onlyOwner {
    price = newPrice;
}

## AI 检测指令

列出所有修改状态变量的 external/public 函数，
标注哪些缺少 onlyOwner / onlyRole / require(msg.sender == ...) 校验。

## 误报排除

以下情况不是漏洞，不要报告：

1. 权限通过 modifier 间接校验，需追踪 modifier 实现
2. 函数设计上就是 permissionless（存款、清算、质押）
3. 权限在父合约或 Diamond 代理中处理
4. 函数仅修改调用者自己的数据（如 balances[msg.sender]）
5. 通过 _msgSender() 等自定义上下文校验
