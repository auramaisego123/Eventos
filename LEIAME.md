# Eventos (Paper 26.3, Java 25)

## Gerar o .jar
- No PC: instale JDK 25 e Maven e rode `mvn package`. O jar sai em `target/`.
- Sem instalar nada: envie a pasta para um repositório no GitHub; a aba Actions gera o jar.

## Usar
1. Jar em `plugins/` do servidor de eventos.
2. `/eventoadm`: escolha o tipo, crie a arena, abra a porta, toque o sino e inicie.
3. `/eventoadm holo` cria o holograma onde você está; `/eventoadm removerholo` apaga.
4. Jogadores: `/evento`, `/evento sair`, `/time`.

## Kits
Botão de papel no `/eventoadm`. Para criar, monte o inventário e use `/eventoadm kit <nome>`.
Os kits ficam em `plugins/Eventos/kits.yml`.

## Staff e porta
- `/eventoadm vanish` (pó cinza/verde no painel) e `/eventoadm lista` (bússola).
- Olhe para uma porta e use `/eventoadm porta`: ferro quando fechado, carvalho quando aberto.
- A sala de espera é definida no menu da arena (relógio).

## Servidor B
Mesmo jar, com `modo: lobby` no config.yml. Os dois precisam estar no mesmo proxy.
Se estiverem em máquinas diferentes, mude `status.host` nos dois e libere a porta 8765 só para o IP do B.

## Mapas
Baixe o mundo Java (.zip) no Planet Minecraft e coloque em `plugins/Eventos/mapas/`.
.rar e schematics não são aceitos.
No Paper 26.x o mundo é convertido para `world/dimensions/minecraft/` na primeira carga. Guarde o .zip original e teste numa cópia do servidor.

## Recompensas
Ajuste os comandos no config.yml. Precisam de um plugin de economia e de um de chaves.
