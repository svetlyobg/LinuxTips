# LinuxTips

![License](https://img.shields.io/github/license/svetlyobg/LinuxTips)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/LinuxTips)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/LinuxTips)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/LinuxTips)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/LinuxTips)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/LinuxTips)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Svetlozar%20Kosev-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Колекция от практични съвети, команди и решения на често срещани проблеми в GNU/Linux (предимно Debian / Ubuntu / Linux Mint).

### Премахване на паролата за login keyring

Отворете терминал и изпълнете:

```bash
seahorse
```

1. Отворете раздела `Passwords` и намерете папката `Passwords: login`.
2. Кликнете с десен бутон и изберете `Change Password`.
3. Въведете текущата парола и оставете полетата за нова парола празни.
4. Рестартирайте — подканата за keyring вече не би трябвало да се появява.

> **Внимание:** Оставянето на празна парола съхранява запазените пароли в keyring без криптиране.

Източник: https://community.linuxmint.com/tutorial/view/916

### Инсталиране на Redshift

```bash
sudo apt-get install redshift redshift-gtk
```

Ако получите грешки като:

```text
Failed to run Redshift
Trying location provider 'geoclue2'...
Unable to connect to GeoClue.
Unable to get location from provider.
```

инсталирайте `geoclue-2.0`:

```bash
sudo apt-get install geoclue-2.0
```

### Конвертиране на аудиокниги в `.mp3`

```bash
ffmpeg -i downloaded_file.aa output.mp3
```

### GNU/Linux стартира в конзола (без GUI)

Можете да изпълните `startx`, за да стартирате графичната среда, или да преконфигурирате display manager-а:

```bash
sudo dpkg-reconfigure lightdm
```

<img src="reconfigure-lightdm.jpg" width="50%" alt="reconfigure-lightdm" />

### Remmina — Protocol plugin RDP is not installed

Премахнете старата инсталация и инсталирайте Remmina с RDP/VNC плъгините от `remmina-next` PPA:

```bash
sudo killall remmina
sudo apt-get purge -y 'remmina*'
sudo apt-get autoremove -y
rm -rf ~/.remmina/remmina.pref
sudo add-apt-repository -y ppa:remmina-ppa-team/remmina-next
sudo apt-get update
sudo apt-get install -y remmina remmina-plugin-rdp remmina-plugin-vnc
```

### Разлика между `init` и `shutdown`

| `init` | Описание | `shutdown` | Описание |
| --- | --- | --- | --- |
| `init 0` | Изключва системата директно. Изисква root права. | `shutdown` | Безопасно изключва системата. |
| | | `shutdown now` | Изключва системата веднага. |
| | | `shutdown -P now` | Изключва захранването на машината веднага. |
| | | `shutdown -H` | Спира системата (halt). |
| | | `shutdown 13:20` | Насрочва изключване за 13:20. |
| `init 1` | Еднопотребителски (авариен) режим: без мрежа и многозадачност, само root има достъп. | | |
| `init 2` | Многопотребителски режим без мрежа (SysVinit). | | |
| `init 3` | Многопотребителски режим с мрежа, без GUI. | | |
| `init 4` | Неизползван / потребителски дефиниран runlevel. | | |
| `init 5` | Многопотребителски режим с мрежа и GUI. | | |
| `init 6` | Рестартира системата директно. Изисква root права. | `shutdown -r` | Безопасно рестартира системата. |
| | | `shutdown -r 09:35` | Насрочва рестарт за 09:35. |
| | | `shutdown -c` | Отменя насрочено изключване или рестарт. |
| `init s` / `init S` | Преминава в режим на поддръжка (еднопотребителски режим само в системната конзола). | | |

### Команда `halt`

`halt` инструктира хардуера да спре всички CPU функции, но оставя захранването включено (подходящо за поддръжка на ниско ниво).

| Команда | Описание |
| --- | --- |
| `halt` | Спира машината (halt) |
| `halt -p` | Изключва захранването на машината |
| `halt --reboot` | Рестартира машината |

### Команда `poweroff`

`poweroff` изпраща ACPI сигнал, който инструктира системата да изключи захранването.

| Команда | Описание |
| --- | --- |
| `poweroff` | Изключва захранването на машината |
| `poweroff --halt` | Спира машината (halt) |
| `poweroff --reboot` | Рестартира машината |

### Команда `reboot`

`reboot` инструктира системата да се рестартира.

| Команда | Описание |
| --- | --- |
| `reboot` | Рестартира машината |
| `reboot --halt` | Спира машината (halt) |
| `reboot -p` | Изключва захранването на машината |

### Лиценз

Този проект е лицензиран под [MIT лиценза](LICENSE).

---

## English

A collection of practical GNU/Linux tips, commands, and troubleshooting notes (mostly for Debian / Ubuntu / Linux Mint).

### How to get rid of the login keyring password

Open a terminal and run:

```bash
seahorse
```

1. Go to the `Passwords` tab and find the folder `Passwords: login`.
2. Right-click it and select `Change Password`.
3. Enter your current password and leave the new password fields blank.
4. Reboot — the keyring prompt should no longer appear.

> **Warning:** Leaving the keyring password blank stores saved credentials unencrypted.

Source: https://community.linuxmint.com/tutorial/view/916

### Install Redshift

```bash
sudo apt-get install redshift redshift-gtk
```

If you get errors like:

```text
Failed to run Redshift
Trying location provider 'geoclue2'...
Unable to connect to GeoClue.
Unable to get location from provider.
```

install `geoclue-2.0`:

```bash
sudo apt-get install geoclue-2.0
```

### Convert audiobooks to `.mp3`

```bash
ffmpeg -i downloaded_file.aa output.mp3
```

### GNU/Linux booting to CLI (no GUI)

You can run `startx` to launch the GUI session, or reconfigure the display manager:

```bash
sudo dpkg-reconfigure lightdm
```

<img src="reconfigure-lightdm.jpg" width="50%" alt="reconfigure-lightdm" />

### Remmina — Protocol plugin RDP is not installed

Purge the broken installation and reinstall Remmina with the RDP/VNC plugins from the `remmina-next` PPA:

```bash
sudo killall remmina
sudo apt-get purge -y 'remmina*'
sudo apt-get autoremove -y
rm -rf ~/.remmina/remmina.pref
sudo add-apt-repository -y ppa:remmina-ppa-team/remmina-next
sudo apt-get update
sudo apt-get install -y remmina remmina-plugin-rdp remmina-plugin-vnc
```

### Difference between `init` and `shutdown`

| `init` | Description | `shutdown` | Description |
| --- | --- | --- | --- |
| `init 0` | Shuts down the system immediately. Can only be performed by root. | `shutdown` | Safely shuts down the system. |
| | | `shutdown now` | Shuts down the system immediately. |
| | | `shutdown -P now` | Powers off the machine immediately. |
| | | `shutdown -H` | Halts the system. |
| | | `shutdown 13:20` | Schedules shutdown for 13:20. |
| `init 1` | Single-user / emergency mode: no networking or multitasking, root access only. | | |
| `init 2` | Multi-user mode without networking (SysVinit). | | |
| `init 3` | Multi-user mode with networking, no GUI. | | |
| `init 4` | Unused / user-defined runlevel. | | |
| `init 5` | Multi-user mode with networking and GUI. | | |
| `init 6` | Restarts the system immediately. Can only be performed by root. | `shutdown -r` | Safely restarts the system. |
| | | `shutdown -r 09:35` | Schedules a reboot at 09:35. |
| | | `shutdown -c` | Cancels a pending shutdown or reboot. |
| `init s` / `init S` | Enters maintenance (single-user) mode using only the system console. | | |

### `halt` command

`halt` instructs the hardware to stop all CPU functions while leaving the machine powered on (useful for low-level maintenance).

| Command | Description |
| --- | --- |
| `halt` | Halts the machine |
| `halt -p` | Powers off the machine |
| `halt --reboot` | Reboots the machine |

### `poweroff` command

`poweroff` sends an ACPI signal instructing the system to power down.

| Command | Description |
| --- | --- |
| `poweroff` | Powers off the machine |
| `poweroff --halt` | Halts the machine |
| `poweroff --reboot` | Reboots the machine |

### `reboot` command

`reboot` instructs the system to restart.

| Command | Description |
| --- | --- |
| `reboot` | Reboots the machine |
| `reboot --halt` | Halts the machine |
| `reboot -p` | Powers off the machine |

### License

This project is licensed under the [MIT License](LICENSE).
