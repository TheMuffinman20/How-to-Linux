# FAQ

## Hoe weet ik of mijn computer UEFI of BIOS gebruikt?

Druk in Windows op **Win + R**, typ `msinfo32` en druk op **Enter**. Bij **BIOS-modus** zie je **UEFI** of **Verouderd** (BIOS).

## Waarom verschijnt mijn USB-stick niet in het opstartmenu?

Controleer of de USB-stick correct geflasht is en of hij aangesloten is voordat je de pc opstart. Verschijnt hij nog steeds niet, open dan de BIOS/UEFI-instellingen en kies de USB-stick handmatig als opstartoptie.


## Wat als BitLocker voorkomt dat ik Linux start?

BitLocker kan om een herstelsleutel vragen nadat je de opstartinstellingen hebt aangepast. Schakel BitLocker uit in Windows voor je begint. Ken je je herstelsleutel niet meer, dan vind je die op [aka.ms/myrecoverykey](https://aka.ms/myrecoverykey).

## Waarom kan ik mijn Windows-bestanden niet openen vanuit Linux?

**Snel opstarten** in Windows vergrendelt je Windows-partitie, waardoor Linux ze niet kan openen. Schakel het uit door **PowerShell** als administrator te openen en dit uit te voeren:

```powershell
powercfg /h off
```

## Wat als de installer Windows niet herkent?

Controleer of je in Windows voldoende vrije ruimte hebt gemaakt. Herkent de installer Windows nog steeds niet, configureer de partities dan handmatig.

## Waarom staat de klok in Windows verkeerd na het opstarten van Linux?

Linux zet de hardwareklok standaard op UTC, Windows op lokale tijd. Laat Linux ook lokale tijd gebruiken:

```bash
timedatectl set-local-rtc 1 --adjust-system-clock
```

## Waarom kan ik niet verbinden met eduroam?

Eduroam vraagt een gebruikersnaam en een wachtwoord, maar de netwerkinstellingen van je shell vragen enkel een wachtwoord. Maak de verbinding daarom aan met `nmcli`, de commandline-tool van NetworkManager:

```bash
nmcli connection add \
  type wifi \
  con-name eduroam \
  ifname wlan0 \
  ssid eduroam \
  wifi-sec.key-mgmt wpa-eap \
  802-1x.eap peap \
  802-1x.phase2-auth mschapv2 \
  802-1x.identity "GEBRUIKERSNAAM@instelling.be" \
  802-1x.password "WACHTWOORD" \
  802-1x.system-ca-certs yes

nmcli connection up eduroam
```

Vervang `wlan0` door de naam van je wifi-kaart (te vinden met `nmcli device`).

## Wat als ik Linux later weer wil verwijderen?

Als je dual-boot gebruikt, kun je de Linux-partities verwijderen en de vrije ruimte teruggeven aan Windows.

> [!CAUTION]
> Verwijder enkel de partities die je zelf voor Linux hebt aangemaakt. Laat de EFI-partitie van Windows staan, anders start Windows niet meer op.

**Via de grafische tool**

1. Typ **Create and format hard disk partitions** in je zoekbalk.
2. Klik met de rechtermuisknop op de Linux-bootpartitie (de kleine partitie) en kies **Delete volume**.
3. Klik met de rechtermuisknop op de Linux-partitie (de grote partitie) en kies **Delete volume**.
4. Klik met de rechtermuisknop op je Windows-partitie (meestal `C:`) en kies **Extend volume**.
5. Klik op **Next** om de vrijgekomen ruimte toe te voegen.

**Via Diskpart**

Kun je een partitie niet verwijderen (je ziet enkel **Help**) of is **Extend volume** grijs? Dan ligt er nog een partitie tussen `C:` en de **Unallocated space**. Verwijder die met Diskpart:

1. Open **PowerShell** als administrator en typ `diskpart`.
2. Typ `list disk` en selecteer je schijf met `select disk <nummer>`.
3. Typ `list partition` en zoek de Linux-partities op basis van hun grootte.
4. Selecteer een partitie met `select partition <nummer>`.
5. Verwijder ze met `delete partition override`.
6. Herhaal stap 4 en 5 voor elke Linux-partitie.

Ga daarna terug naar **Create and format hard disk partitions** en breid `C:` uit zoals hierboven.

> [!NOTE]
> Bij andere vragen kun je langskomen bij het IT-Lab, waar studenten en lectoren klaarstaan om je zo snel en zo goed mogelijk te helpen. Kom gerust eens langs!