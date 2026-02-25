# OpenClaw 子智能体 (Sub Agent) 协作开发流程规范

本规范旨在通过主智能体（Architect）与子智能体（Developer/Tester）的协作，实现高效、并行的软件系统开发。

## 1. 目录结构规范
所有开发项目应遵循以下目录布局：
- `/home/dts-project/<project_name>/src/` : 源代码文件
- `/home/dts-project/<project_name>/docs/` : 设计文档与 API 规范
- `/home/dts-project/<project_name>/tests/` : 测试脚本
- `/home/dts-project/<project_name>/TODO.md` : 任务追踪清单

## 2. 协作流程

### 2.1 任务派发 (Dispatch)
主智能体使用 `sessions_spawn` 启动任务。派发指令必须包含：
1. **参考文件路径**（位于 `/home/knowledge_base/` 或项目 `docs/`）
2. **明确的目标文件**
3. **完成后的验证要求**（如：必须通过编译或单元测试）

### 2.2 子智能体行为准则 (Agent Protocol)
子智能体在执行任务时应：
- **只读权限**：可以读取 `knowledge_base`，但严禁直接修改。
- **原子化提交**：每个任务只负责其分配的文件，避免对其他模块的意外修改。
- **环境隔离**：在 `exec` 调试时，确保在项目指定的 `build` 或 `temp` 目录下操作。

### 2.3 进度汇报 (Announce)
任务结束后，子智能体的通告（Announce）应包含：
- **Status**: Success/Error/Timeout
- **Files Modified**: 修改的文件列表
- **Test Summary**: 测试通过情况（如有）

## 3. 质量控制 (QA)
- 所有合并至 `src/` 的代码必须经过测试子智能体的 `pytest` 扫描。
- 主智能体负责最终的 `Review` 和 `Memory` 记录。

## 4. 知识沉淀
- 开发过程中产生的新技术点应记录至 `/home/knowledge_base/tech_notes.md`。
- 重大版本迭代需更新 `/home/knowledge_base/system_architecture.md`。
