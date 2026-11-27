# Changelog — Iter [DG Fork]

## [205.1] - 2026-11-27
### Adicionado
- **Tradução PT-BR (`loc/portuguese.txt`):** Tradução dos menus e configurações para Português (Brasil), definida como padrão em `lua/menumanager.lua`.
- **Auto-Updater:** Configurado com sufixo `[DG Fork]` e suporte ao Download Manager do SuperBLT (`dgmods-pd2/Iter`).

### Corrigido
- **Proteção Anti-Crash de Navegação:** Adicionadas verificações defensivas em `lua/copactionwalk.lua` e `lua/navigationmanager.lua` antes de chamar `script_data()` e `:alive()` em `nav_point`, `door_list` e `navlink` quando o objeto é um `userdata` não-Unit.
