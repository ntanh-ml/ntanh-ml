# 阮俊英 Tuan Anh Nguyen

來自越南的數位機電碩士生（中國文化大學，預計 2028 年 1 月左右畢業），希望留在台灣做**自動化、影像檢測或製程／設備資料**的工作。
M.S. student in Digital Mechatronics in Taiwan (expected around Jan 2028), from Vietnam. Looking for work in **automation, machine vision or process and equipment data**.

## 先看這三個 Start here

| 專案 Project | 做什麼 What it does | 結果 Result |
|---|---|---|
| [vision-plc](https://github.com/ntanh-ml/vision-plc) | YOLO 判斷瓶蓋好壞（合成影像），經 Modbus TCP 交給模擬 PLC 剔除<br>YOLO checks bottle caps in synthetic images; a simulated PLC rejects the bad ones | 500 個模擬產品：253 個不良品全部剔除，誤剔除 0<br>500 simulated products: all 253 bad ones rejected, no false rejects |
| [plc-manmanxue](https://github.com/ntanh-ml/plc-manmanxue) | 台達 DVP 階梯圖與 CODESYS ST 程式，附檢查紀錄<br>Delta DVP ladder and CODESYS ST programs with check logs | 12 集的程式，其中 9 集由我在台達模擬器上操作<br>Programs for 12 episodes; I ran 9 of them myself in Delta's simulators |
| [spc-sql](https://github.com/ntanh-ml/spc-sql) | 用管制圖和 SQL 找製程異常（模擬資料）<br>Control charts and SQL to find process shifts (simulated data) | 六條規則全開，和只用 3σ 相比：抓到漂移的中位數從 20 組縮短到 12 組，但正常 48 組內的誤報率從 15% 升到 64%<br>All six rules vs 3σ only: median time to catch a drift 20 → 12 subgroups, false alarms over 48 normal subgroups 15% → 64% |

## 其他 More

- [secom-yield](https://github.com/ntanh-ml/secom-yield)：公開的半導體真實資料，用模型挑出該多檢查的產品。結論是證據還不夠。<br>Public semiconductor data: does a model pick products to inspect better than chance? Not enough evidence yet.
- [csharp-modbus](https://github.com/ntanh-ml/csharp-modbus)：用 C# 監視模擬 PLC，斷線自動重連，舊數字會標示過期。<br>C# monitor for a simulated PLC: reconnects by itself and marks stale values.
- [ai-agent-manmanxue](https://github.com/ntanh-ml/ai-agent-manmanxue)：分揀線故障診斷（模擬資料）。同樣 96 題，本機 AI Agent 答對 49 題，手寫規則答對 95 題。<br>Fault diagnosis on a simulated sorting line: on the same 96 cases, a local AI agent got 49 right, hand-written rules 95.
- [ml-manmanxue](https://github.com/ntanh-ml/ml-manmanxue)：YouTube 頻道「[ML 慢慢學](https://www.youtube.com/@ml-step-by-step)」機器學習系列的 notebook。<br>Notebooks for the machine learning series on my YouTube channel.

## 請先了解 Please note

- 這些專案都在電腦上完成，還沒有接過真的相機、PLC 或產線；前六個專案的 README 都寫明限制。<br>Everything here runs on a computer. None of it has been connected to a real camera, PLC or production line; the READMEs of the first six projects list their limits.
- 程式和文件大部分由 AI 撰寫；專案題目和公開內容由我決定。<br>Most of the code and documents were written by AI. I chose the topics and decided what to publish.

語言 Languages：越南語（母語 native）、中文、English
