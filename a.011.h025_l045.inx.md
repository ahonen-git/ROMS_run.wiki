# a.011.h025_l045.inx

## Model configuration

## Performance
256 cores, DT=120, using biharmonic, case003

|Month|Secs      |Hours|
|-----|----------|-----|
|12   |377338    |10.3 |

## Experimental cases

|Case|Description|
|----|-----------|
|001 |Start case, DT is set to 120 (originally 360); aborted on 0000-10|
|002 |Added TS_DIF2, UV_VIS4 and MIX_ISO_TS in H file; change VISC4 = 3.5d12 (originally 3.5d11)|
|003 |Same as 002, but VISC4=3.5d11|
|004 |Truely same as 003, this rerunning is updating for restart in ROMS_run|
|005 |Same as 004, but turn off LtracerCLM|
