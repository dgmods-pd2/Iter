# Changelog — Iter [DG Fork]

## [205.2] - 2026-11-28
### Corrigido
- **Deadlock de navlinks (`lua/copactionwalk.lua`):** Armazena e limpa `itr_reserved_navlink_element` em `on_exit()` e `itr_delete_path_ahead()`, e valida `alive()` ao trocar para navlinks irmãos (impedindo bots de travarem em escadas/janelas ao ir reviver).
- **Coordenadas Keepers/CrewCommander (`lua/coplogictravel.lua`):** `_begin_coarse_pathing` agora usa `get_nav_seg_from_pos(obj.pos, true)` para não apagar `obj.pos` de objetivos próximos à borda do navmesh.
- **Anti-crash e limpeza de rota (`lua/copbrain.lua`):** Checa `alive(objective.follow_unit)` em `clbk_coarse_pathing_results` e limpa `my_data.advance_path` após `itr_append_next_step`.

## [205.1] - 2026-11-27
### Adicionado
- **Tradução PT-BR (`loc/portuguese.txt`):** Tradução dos menus e configurações para Português (Brasil), definida como padrão em `lua/menumanager.lua`.
- **Auto-Updater:** Configurado com sufixo `[DG Fork]` e suporte ao Download Manager do SuperBLT (`dgmods-pd2/Iter`).

### Corrigido
- **Proteção Anti-Crash de Navegação:** Adicionadas verificações defensivas em `lua/copactionwalk.lua` e `lua/navigationmanager.lua` antes de chamar `script_data()` e `:alive()` em `nav_point`, `door_list` e `navlink` quando o objeto é um `userdata` não-Unit.
