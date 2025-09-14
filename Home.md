Welcome to the playdate-text-rpg-template wiki!

This is a text-based game template with RPG elements. An example adventure can be found in the file dialog_01.lua. Below is a brief documentation describing all possible node types.

# Dialog Nodes — Field Tables (EN)

Scripts are arrays of node tables. Routing uses stable `node.id`. If `target` is missing, flow advances sequentially.

## Common fields
| Field  | Type   | Required | Default | Description             |
| ------ | ------ | -------- | ------- | ----------------------- |
| id     | number | no       | —       | Stable jump identifier  |
| type   | string | yes      | —       | Node type selector      |
| target | number | no       | —       | Next node `id` on exit  |

---

## `line`
| Field   | Type   | Required | Default | Description            |
| ------- | ------ | -------- | ------- | ---------------------- |
| text    | string | yes      | —       | Text content           |
| speaker | string | no       | —       | Speaker label          |
| target  | number | no       | —       | Jump on completion     |

Notes: typing effect; **A** skips/advances; **B** opens menu.

---

## `item`
| Field   | Type   | Required | Default | Description            |
| ------- | ------ | -------- | ------- | ---------------------- |
| item    | string | yes      | —       | Item name to add       |
| text    | string | yes      | —       | Text content           |
| speaker | string | no       | —       | Speaker label          |
| target  | number | no       | —       | Jump on completion     |

Notes: behaves like `line`, then adds `item` to `inventory`.

---

## `stat`
| Field   | Type   | Required | Default | Description                 |
| ------- | ------ | -------- | ------- | --------------------------- |
| stat    | string | yes      | —       | Stat name to modify         |
| delta   | number | yes      | —       | Value added to the stat     |
| text    | string | no       | —       | Optional narration          |
| speaker | string | no       | —       | Speaker label               |
| target  | number | no       | —       | Jump on completion          |

Notes: applies `stats[stat] += delta` before advancing.

---

## `midCheckLine`
| Field   | Type   | Required | Default | Description   |
| ------- | ------ | -------- | ------- | ------------- |
| text    | string | yes      | —       | Info text     |
| speaker | string | no       | —       | Speaker label |

Notes: **always** advances sequentially; ignores `target`.

---

## `choice`
| Field   | Type  | Required | Default | Description          |
| ------- | ----- | -------- | ------- | -------------------- |
| prompt  | string| yes      | —       | Question/header      |
| options | array | yes      | —       | List of option rows  |

**Option row fields**
| Field        | Type          | Required | Default | Description                     |
| ------------ | ------------- | -------- | ------- | ------------------------------- |
| label        | string        | yes      | —       | Visible option text             |
| target       | number        | no       | —       | Jump on select                  |
| requireStat  | table `{name, value}` | no | — | Minimum stat requirement        |
| requireItem  | string        | no       | —       | Required item in inventory      |
| lockedLabel  | string        | no       | "???"   | Label when option is locked     |

Notes: D‑pad navigation with scrolling; **A** selects available option; **B** opens menu.

---

## `check`
| Field          | Type   | Required | Default | Description                              |
| -------------- | ------ | -------- | ------- | ---------------------------------------- |
| skill          | string | yes      | —       | Stat name used for base dice             |
| difficulty     | number | yes      | —       | Required successes (5–6)                 |
| success        | array  | no       | —       | Nodes injected on success                |
| fail           | array  | no       | —       | Nodes injected on failure                |
| successTarget  | number | no       | —       | Fallback jump if `success` has no target |
| failTarget     | number | no       | —       | Fallback jump if `fail` has no target    |

Notes: 0–2 Risk Dice; Misfortune from `checks.lua` adjusts rolls; result injects a summary `midCheckLine` plus branch; ID map is rebuilt after insertion.

---

## `image`
| Field           | Type    | Required | Default | Description                              |
| --------------- | ------- | -------- | ------- | ---------------------------------------- |
| image           | string  | yes      | —       | Path for `graphics.image.new`            |
| caption         | string  | no       | —       | Bottom caption                           |
| waitForA        | boolean | no       | true    | Press **A** to continue                  |
| durationSeconds | number  | no       | —       | Auto‑advance if `waitForA == false`      |
| target          | number  | no       | —       | Jump on completion                       |

Notes: fullscreen handler; Dialog does not draw the panel.

---

## `chapterEnd`
| Field           | Type    | Required | Default           | Description                                   |
| --------------- | ------- | -------- | ----------------- | --------------------------------------------- |
| title           | string  | no       | "Chapter Complete"| Heading text                                  |
| subtitle        | string  | no       | —                 | Subheading                                    |
| waitForA        | boolean | no       | true              | Press **A** to continue                       |
| durationSeconds | number  | no       | —                 | Auto‑advance if `waitForA == false`           |
| nextModule      | string  | no       | —                 | Module to `import` before switching           |
| nextGlobal      | string  | yes      | —                 | Global table name of the next script          |

Notes: on continue, (optionally) `import(nextModule)`; then `self.switch("dialog", { script = _G[nextGlobal], ... })`.
