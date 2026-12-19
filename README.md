<h2><img src="./assets/gigabyte-control-center.svg" alt="" width="40" align="absmiddle" />&nbsp;&nbsp;Gigabyte Control Center</h2>

**Eine Linux-Steuerung für Lüfter, Leistung und Tastaturbeleuchtung des Gigabyte G5 KF**

Unter Windows regelt Gigabytes Fn Control Center Lüfter und Leistungsmodus. Unter Linux macht das dieses Programm, mit Tray-Symbol und eigener Lüfterkurve.

### So funktioniert’s

- Vier Leistungsmodi wie unter Windows, dazu Farbe und Helligkeit der Tastatur.
- Lüfter automatisch, auf Maximum, mit fester Drehzahl oder nach eigener Temperaturkurve.
- Grundlage sind die tuxedo-drivers, denn das G5 KF basiert auf Clevo.

### Installation unter NixOS

```nix
inputs.gigabyte-control-center.url = "github:notflask/gigabyte-control-center";

modules = [
  inputs.gigabyte-control-center.nixosModules.default
  { services.gigabyte-control-center.enable = true; }
];
```

Lass nicht gleichzeitig TUXEDO Control Center oder tailord laufen, sonst streiten sie um die Lüfter.

[Anleitung](docs/ANLEITUNG.md) · [NixOS-Modul](nix/)
