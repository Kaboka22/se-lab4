| Tesztelt követelmény | Elvárt kimenet/eredmény |
|---------------------|-----------------------------------|-----------------|------------------------|
| van legalább 1 torpedó a hajóban (mindkét raktárban 10-10) | SUCCESS<br>SUCCESS |
| nincs torpedó az elsődleges raktárban, de van a másodlagosban | SUCCESS<br>SUCCESS |
| nincs torpedó egyik raktárban sem | SUCCESS<br>FAIL |
| van torpedó mindkét raktárban (2+1) | SUCCESS<br>SUCCESS<br>SUCCESS |
| van torpedó mindkét raktárban (2+0) | SUCCESS<br>SUCCESS<br>SUCCESS |
| van 1 torpedó az elsődleges raktárban, nincs a másodlagosban | SUCCESS<br>SUCCESS<br>FAIL |
| van torpedó mindkét raktárban (1+1) | SUCCESS<br>SUCCESS |
| nincs torpedó egyik raktárban sem | SUCCESS<br>FAIL |
