In your local work area you should have the file `mu4e_cable_ana.sh` in dunegpvm03.fnal.gov.

Then, go to the area where this file is located and run:

```bash
source mu4e_cable_ana.sh
```
Then, in your terminal you can attach the root file:

```bash
root -l root://fndcadoor.fnal.gov/pnfs/fnal.gov/usr/mu2e/tape/phy-rec/rec/mu2e/CRV_wideband_cosmics/CRVWB-000-004-000/root/fb/27/rec.mu2e.CRV_wideband_cosmics.CRVWB-000-004-000.001365_000.root
```

Then you can try the commands:

```bash
run->Draw("pulseHeight[0][1]")
```
![image](https://github.com/rvizarreta/TMS_mu2e/assets/34606228/682a286c-7d42-4055-8e32-c015adca2031)

```bash
run->Draw(“LEtime[0][1]>>(1000, 900, 1000)")
```
![image](https://github.com/rvizarreta/TMS_mu2e/assets/34606228/c6e2a1d9-70cb-48ab-9b3b-5d4f371cca45)

We can also create a file we can analyze the data in root by:

```bash
run->MakeClass("myclass")
```

This makes the analysis file `myclass.C` and `myclass.h`.

Also, this root file can be downloaded from its remote source. First we need to copy it to our current work area:

```bash
xrdcp root://fndcadoor.fnal.gov/pnfs/fnal.gov/usr/mu2e/tape/phy-rec/rec/mu2e/CRV_wideband_cosmics/CRVWB-000-004-000/root/fb/27/rec.mu2e.CRV_wideband_cosmics.CRVWB-000-004-000.001365_000.root .

```

Now we can just download it if required.