# rimfrost-regel-rtf-manuell-komplettering changelog

Changelog of rimfrost-regel-rtf-manuell-komplettering.

## 0.4.0 (2026-12-29)

### Features

-  lägg till dep-check workflow för interna beroenden ([af93d](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/af93d5d6f2b5e06) Ulf Slunga)  

## 0.3.0 (2026-12-22)

### Features

-  bump rimfrost-framework-regel-komplettering to 0.6.0 so the SID check sends anvandare as Idtyp (FKPOC-1653) ([220f4](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/220f4d69b02b501) LisaWedin_Ductus)  

### Dependency updates

- update forsakringskassan/.github digest to 28e041c ([b58db](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/b58db9760e18e20) renovate[bot])  
## 0.2.1 (2026-12-08)

### Bug Fixes

-  åtgärda review-kommentarer (FKPOC-1574) ([317cf](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/317cfa26b093321) LisaWedin_Ductus)  
-  rename task to "Komplettering" (FKPOC-1574) ([b3400](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/b34003f9a3bf4b6) LisaWedin_Ductus)  

### Dependency updates

- update dependency se.fk.rimfrost.framework.regel:rimfrost-framework-regel to v1.7.2 ([e2afe](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/e2afe312d597964) renovate[bot])  
## 0.2.0 (2026-12-02)

### Features

-  Bump dependencies ([9d8ef](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/9d8ef3a9ab7fd90) Lars Persson)  

### Dependency updates

- update forsakringskassan/.github digest to 1c8b290 ([fe83a](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/fe83acc455af2f0) renovate[bot])  
## 0.1.6 (2026-11-26)

### Bug Fixes

-  Bump rimfrost-framework-regel-komplettering version to 0.4.4 ([a5846](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/a58461cd5a49dd8) Lars Persson)  

## 0.1.5 (2026-11-25)

### Bug Fixes

-  update config to describe folkbokförd check ([cb5ce](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/cb5ce8f66bcffa8) Ulf Slunga)  

## 0.1.4 (2026-11-24)

### Bug Fixes

-  make personnummer typId configurable via komplettering.personnummer-typ-id property ([efe65](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/efe65bd8363bc51) Ulf Slunga)  

## 0.1.3 (2026-11-23)

### Bug Fixes

-  Bump dependencies ([0e2cf](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/0e2cf774731017e) Lars Persson)  
-  Add regelutfall and kommentar columns to common_data table ([9dff8](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/9dff83546e21d64) Lars Persson)  
-  Add kafka.cancelled.topic to application.properties ([d3325](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/d3325f03cc5d447) Lars Persson)  
-  Cleanup replyTo leftovers ([44df4](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/44df47e0c068592) Lars Persson)  

### Dependency updates

- update dependency se.fk.rimfrost.framework.regel:rimfrost-framework-regel to v1.6.2 ([2477f](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/2477fa7522b0365) renovate[bot])  
- update forsakringskassan/.github digest to cbc0db8 ([93c4d](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/93c4dc2f6e1b0ef) renovate[bot])  
## 0.1.2 (2026-11-12)

### Bug Fixes

-  Narrow catch to JsonProcessingException in harGiltigFolkbokforingData ([86abe](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/86abee1f578a2ad) Ulf Slunga)  
-  Validate required folkbokforing fields in JSON data ([699bb](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/699bb913a0f0672) Ulf Slunga)  
-  Require folkbokforing in sakfragorStallningstaganden for komplettering ([553ce](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/553cea7ffe1c0ce) Ulf Slunga)  
-  Remove redundant mp.messaging.incoming.identitet-uppdaterad.topic property ([5c4d4](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/5c4d4a41ade716c) Ulf Slunga)  
-  Implement getPrenumerationsIdentiteter and add identitet prenumeration config ([fb38b](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/fb38b3b6fc965f6) Ulf Slunga)  
-  add implementation plan for FKPOC-1270 and update krav.md ([5ef98](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/5ef982a69c1dd34) Ulf Slunga)  
-  add reverse-engineered requirements document for existing functionality ([7f257](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/7f257b50d0e5023) Ulf Slunga)  

## 0.1.1 (2026-11-10)

### Bug Fixes

-  add status notification topic to app.properties ([57ead](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/57ead852f4cd6df) Nils Elveros)  

### Other changes

**Update src/main/resources/application.properties**

* Co-authored-by: larpersso &lt;254442132+larpersso@users.noreply.github.com&gt; 

[514dc](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/514dce989570291) NilsElveros *2026-11-10 13:50:51*


## 0.1.0 (2026-11-09)

### Features

-  Bump dependencies ([f7b1d](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/f7b1d7ac480fd19) Lars Persson)  

### Bug Fixes

-  adapt OUL test to framework-regel-komplettering 0.3.0 (FKPOC-1166) ([a844a](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/a844ac3eaa58f5c) LisaWedin_Ductus)  
-  drop redundant application.config.path in test config (FKPOC-1166) ([a290e](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/a290e894b5b7624) LisaWedin_Ductus)  
-  address review comments (FKPOC-1166) ([176dc](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/176dc9f4a993337) LisaWedin_Ductus)  

### Dependency updates

- add renovate.json ([674bc](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/674bc82feff609c) renovate[bot])  
### Other changes


## 0.0.8 (2026-11-03)

### Bug Fixes

-  Update to new rimfrost-framework-regel-komplettering version ([a6eb1](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/a6eb1ae36563b50) Lars Persson)  

## rimfrost-1_2 (2026-09-23)

## 0.0.7 (2026-09-23)

### Bug Fixes

-  Bump rimfrost-referensdata-erbjudande version ([4c5cc](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/4c5cc940a69b44f) Lars Persson)  

## 0.0.6 (2026-09-18)

### Bug Fixes

-  Bump rimfrost-framework-regel-komplettering version ([85bba](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/85bbae9fb990b4c) Lars Persson)  

## 0.0.5 (2026-09-17)

### Bug Fixes

-  replace rimfrost-regel-rtf-manuell-openapi with rimfrost-regel-rtf-manuell-komplettering-openapi ([2b39f](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/2b39fe2f58619bc) Ulf Slunga)  

## 0.0.4 (2026-09-17)

### Bug Fixes

-  Bump rimfrost-framework-regel-komplettering version ([444aa](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/444aad813d5a811) Lars Persson)  

## 0.0.3 (2026-09-16)

### Bug Fixes

-  removed out commented row ([5414c](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/5414c6edba89499) Nils Elveros)  
-  fix comments ([8596f](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/8596fad6a2ac972) Nils Elveros)  
-  minor adjustment to config.yaml ([21379](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/2137935b199403c) Nils Elveros)  
-  add configuration to make the rule run correctly ([9475e](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/9475ee2b441f5d7) Nils Elveros)  

## 0.0.2 (2026-09-14)

### Bug Fixes

-  added controller for komplettering ([9fac6](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/9fac6bdaf313330) Nils Elveros)  
-  remvoed unused file ([37599](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/37599177c891f4a) Nils Elveros)  
-  dependencies, dockerfiles etc ([fb5c5](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/fb5c57fb36b8613) Nils Elveros)  
-  add KompletteringService and tests ([f8b84](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/f8b84e66f18ad6e) Nils Elveros)  

### Other changes

**Update src/main/java/se/fk/github/rtf/manuell/komplettering/logic/RtfKompletteringService.java**

* Co-authored-by: larpersso &lt;254442132+larpersso@users.noreply.github.com&gt; 

[78290](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/78290140cae1ea6) NilsElveros *2026-09-14 10:54:45*


## 0.0.1 (2026-09-02)

### Bug Fixes

-  Add initial repository structure ([9ed18](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/9ed180c9e8f979f) Lars Persson)  

### Other changes

**Initial commit**


[2c97a](https://github.com/Forsakringskassan/rimfrost-regel-rtf-manuell-komplettering/commit/2c97ad491039ddf) larpersso *2026-09-02 08:24:16*


