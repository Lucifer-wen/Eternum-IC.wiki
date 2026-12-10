# Modes

You choose a mode when you start a new game. You can change it at any time under
**Preferences → IC-MOD**, and the change takes effect immediately.

| Mode | Nancy | Annie | MC calls Nancy "Mom" | Share the MC's last name |
|---|---|---|---|---|
| **Full Incest** | Mom | Sister | ✔ | Annie, Nancy, Dalia, Penelope |
| **Nancy as Mom** | Mom | – | ✔ | Nancy, Dalia, Penelope |
| **Annie as Sister** | – | Sister | – | Annie |
| **Mom + Half-Sister** | Mom | Half-sister | ✔ | Annie (Nancy and her daughters keep "Carter") |
| **Aunt + Stepsister** | Aunt | Stepsister | – | – |
| **Disabled** | Original game | | | |

In the modes where Annie is the MC's sister or half-sister, her father is
renamed: to *Grandpa* in **Full Incest** and **Annie as Sister**, and to
*Annie's Uncle* in **Mom + Half-Sister**.

## Things to know

- **Saves:** your save stores only the chosen mode. When you load a save, roll
  back or return to the main menu, the mod applies that save's mode again.
- **Speed:** the first mode switch of a session takes about half a second.
  After that, a switch takes about a millisecond, and the mod costs nothing
  while you play.
- **Compatibility:** the Bonus Mod and the Multi-Mod are detected automatically.

---

<sub>For contributors: every mode is defined in `core/modes.rpy`. A mode is a
list of map groups (`maps/<group>/`); when two groups change the same line,
the later group wins.</sub>
