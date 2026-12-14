# 渡言 Duyan 工作约定

- 这是公开仓库：不放本机路径、账号和参考字体的渲染图（见 `.gitignore`）。
- 仓库定位看 README。设计、画字或改字时查 [设计与造字方式](docs/DESIGN.md) 和 [造字规范](docs/RULES.md)，涉及汉字时一并查 [汉字结构规范](docs/STRUCTURE.md)，按造字规范验收。
- 所有字形从零绘制，不引用、不描摹任何现成字体的轮廓。
- 合入前检查：`python3 build.py`（平时构建和检查也用它：先按设计意图检查字形，再生成 `sample/Duyan-Sample.otf`，字形没变时输出逐字节不变）。小样页在仓库目录运行 `python3 -m http.server 8766` 后打开 `/sample/`。
