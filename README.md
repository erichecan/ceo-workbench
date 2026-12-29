# CEO Workbench

![A workbench for tasks, documents, and business operations](assets/readme/ceo-workbench-hero.svg)

> Keep business tasks, documents, and operating information in one workspace.

CEO Workbench combines a web workspace for tasks, finance, and documents with a separate set of business workflow tools. The website and the supporting automation are maintained in the same repository and can be developed independently.

## Repository areas

- `site/` — web workbench
- `tasks/`, `finance/`, and `docs/` — workbench areas
- `src/` — supporting workflow tools

## Development

Install the Node.js dependencies, then use the scripts in `package.json` to start the site or run the workflow tools. Configure local credentials outside version control.

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
