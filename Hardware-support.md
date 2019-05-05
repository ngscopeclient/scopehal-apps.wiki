The list below shows acquisition hardware supported by glscopeclient.

| Driver name | Transport | Vendor | Models | Notes |
| ---------|-----------|--------|--------|-------|
| lecroy_scpi | TCP/IP | Siglent, Teledyne LeCroy | Siglent scopes implementing the LeCroy SCPI command set | Tested on SDS1204. Teledyne LeCroy WaveAce series is a Siglent OEM design and uses this driver, not "lecroy_vicp"
| lecroy_vicp | TCP/IP | Teledyne LeCroy | All MAUI scopes | Tested on WaveSurfer 3000 and WaveRunner 8000 series. Must configure remote for VICP mode, not LXI. Use "lecroy_scpi" driver for WaveAce series. |
| rigol_lan | TCP/IP | Rigol | All models with Ethernet | Tested on DS1104Z. |