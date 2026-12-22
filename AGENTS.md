# Development instructions

## Active owner direction — universal Design System (library first)

Read the [canonical universal UI roadmap](https://github.com/jihadelsayed/Neetechs_Design_System/blob/main/docs/UNIVERSAL_DESIGN_SYSTEM_PLAN.md) before UI work. Shared tokens, icons, controls, layouts, themes, transparency, glass effects and motion belong in Neetechs_Design_System. Implement and qualify missing reusable UI there first; then consume a compatible version here. Use Neetechs.UI for compatible Qt Quick, generated palette/QSS and adapters for Qt Widgets, @neetechs/ui for web, and generated platform tokens/assets for other native stacks. No duplicated shared components, forced toolkit rewrite or app-local design system. Keep domain logic, service contracts and app-specific screens here. Preserve security, permissions and current behavior. This is the scoped exception to companion-repo write restrictions for shared UI only; coordinate active agents, preserve uncommitted work, record blockers rather than duplicating code, use main and [skip ci], no automatic publication/deployment. Migrate after the relevant library pilot is qualified.


