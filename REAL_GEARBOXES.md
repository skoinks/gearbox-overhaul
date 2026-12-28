# Real gearboxes

**Real gearboxes** is on by default. Each of the game's 120 trucks gets the number of gears, their spacing and the shift pattern of its real gearbox.

To switch it off, open MODS > Gearbox Overhaul in the main menu, turn off **Real gearboxes** and restart the game.

To get the real patterns, leave **Shift pattern** on The truck's own. A pattern picked there replaces the real one, and the gears stay.

- The slowest and the fastest gear keep the speed of the gearbox you fitted in the garage. The gears between are spaced like the real ones.
- Low range is still up to the gearbox you fitted. Trucks with more than 18 gears and the Kirovets K-700 have no low range lever: with a
  gearbox that has low range, their own gears start that low.
- A truck with a real automatic gets an automatic's selector. A powershift gets + and -.
- Modded trucks aren't in the list. Give them one with a file, as below.

## Your own choice for a truck

Works for any truck, modded ones too, with Real gearboxes on or off.

1. Make a folder named `gearboxes` in `Documents\My Games\SnowRunner`, and a text file in it with any name that ends in `.txt`.
2. Write a line for each truck: its id, `=`, and what it gets. Text after `#` is ignored.
3. Restart the game.

| Line | What the truck gets |
|---|---|
| `chevrolet_kodiakc70 = eaton_rt_14610` | A gearbox from the list at the end of this page |
| `chevrolet_kodiakc70 = 13` | 13 gears on the usual H |
| `chevrolet_kodiakc70 = 13 dogleg` | 13 gears on another pattern |
| `chevrolet_kodiakc70 = dogleg` | Only the pattern, with its own number of gears |
| `chevrolet_kodiakc70 = usual` | Its own gears on the usual H, also with Real gearboxes on |

A truck can have 2 to 36 gears. The patterns are usual, dogleg, range_box, splitter, double_h, ring_reverse, twin_stick, sequential and
automatic.

A truck's id is in the table below. For any truck you're driving, it's in Shift pattern's description, in Settings > MODS.

If a truck doesn't get what you wrote, `sr_shift_patterns.txt` in `Documents\My Games\SnowRunner` says why.

## Every truck

The last column says how well the truck, its gearbox and its pattern are documented together: **documented**, **likely**, or **typical**
where at least one of them is our best guess. A typical one gets the usual layout for that kind of gearbox. If you know better, open an
issue with a source.

| Truck | Its id | Gearbox | Gears | Shifter | Sources |
|---|---|---|---|---|---|
| AAC-58DW | `aac_58dw` | Peugeot BA7 5-speed (UMM Alter II) | 5 | manual | typical |
| ANK MK38 | `ank_mk38` | Allison MT654CR 5-speed | 5 | automatic | likely |
| ANK MK38 CIVILIAN | `ank_mk38_ht` | Allison MT654CR 5-speed | 5 | automatic | likely |
| Ankatra 1160 | `ankatra_1160` | Valmet 1502 16-speed tractor box | 16 | manual | typical |
| Aramatsu Forester | `aramatsu_forester` | John Deere 1210E hydrostatic 2 ranges | 2 | automatic | typical |
| AVENHORN A15 | `avenhorn_a15` | Fuller RTO-12513 13-speed (older) | 13 | manual | typical |
| Azov 42-20 Antarctic | `azov_4220_antarctic` | ZF 16S Ecosplit overdrive (TO) 16S2220TO | 16 | manual | typical |
| Azov 43-191 "Sprinter" | `azov_43_191_sprinter` | ZF 16S Ecosplit overdrive (TO) 16S2220TO | 16 | manual | likely |
| Azov 5319 | `azov_5319` | Allison 4500 6-speed with a lever | 6 | automatic | typical |
| Azov 64131 | `azov_64131` | ZF 16S Ecosplit overdrive (TO) 16S2220TO | 16 | manual | likely |
| Azov 67096 "Atom" | `azov_670963n` | ZF 16S Ecosplit overdrive (TO) 16S2220TO | 16 | manual | typical |
| Azov 73210 | `azov_73210` | ZF 16S Ecosplit overdrive (TO) 16S2220TO | 16 | manual | typical |
| BOAR 45318 | `boar_45318` | Allison M6620 6-speed off-highway | 6 | automatic | typical |
| Burlak 6x6 | `burlak_6x6` | GAZ Gazelle 5-speed | 5 | manual | typical |
| Caterpillar 745C | `cat_745c` | Caterpillar 745C CX38 9-speed powershift | 9 | automatic | typical |
| Caterpillar 770G | `cat_770g` | Caterpillar 770G 7-speed powershift | 7 | automatic | likely |
| Caterpillar CT680 | `cat_ct680` | Fuller RTLO-18918B 18-speed | 18 | manual | likely |
| Caterpillar CT681 | `cat_ct681` | Caterpillar CX31 6-speed | 6 | automatic | typical |
| Caterpillar TH357 | `cat_th357` | Caterpillar TH357D 6-speed powershift | 6 | + and - | typical |
| Chevrolet Apache | `chevy_apache` | GM SM420 4-speed | 4 | manual | likely |
| Chevrolet CK1500 | `chevrolet_ck1500` | GM 4L60/4L65E 4-speed | 4 | automatic | typical |
| Chevrolet Kodiak C70 | `chevrolet_kodiakc70` | GM SM465 4-speed with 2-speed axle | 8 | manual | documented |
| DAN 96320 | `dan_96320` | YaMZ-239 9-speed (5 + 4 range) | 9 | manual | likely |
| DERRY "SAVIOR" | `derry_savior` | Allison 4700 SP 7-speed | 7 | automatic | likely |
| Derry Longhorn 3194 | `derry_longhorn_3194` | Allison CLT/CLBT 750 and 754 5-speed | 5 | automatic | typical |
| Derry Longhorn 4520 | `derry_longhorn_4520` | Allison CLT/CLBT 750 and 754 5-speed | 5 | automatic | typical |
| Derry Special 15C-177 | `derry_special_15c177` | Allison 4500 RDS/SP 6-speed | 6 | automatic | likely |
| DON 71 | `don_71` | VAZ-2121 4-speed | 4 | manual | typical |
| EarthRoamer LTi | `earthroamer_lti` | Ford 10R140 TorqShift 10-speed | 10 | automatic | typical |
| EarthRoamer SX | `earthroamer_sx` | Allison 1000/1750 6-speed | 6 | automatic | typical |
| FEMM 37-AT | `femm_37at` | ZF 9S1310 9-speed (8 plus crawler) | 9 | manual | typical |
| Fleetstar F2070A | `international_fleetstar_f2070a` | Fuller RTO-12513 13-speed (older) | 13 | manual | likely |
| Ford CLT9000 | `ford_clt9000` | Fuller RTO-12513 13-speed (older) | 13 | manual | typical |
| Ford F 750 | `ford_f750` | US medium truck 5-speed Clark 285V type | 5 | manual | typical |
| Freightliner 114SD | `freightliner_114sd` | Allison 4500 RDS/SP 6-speed | 6 | automatic | typical |
| Freightliner FLD 120 | `freightliner_fld120` | Fuller RTLO-16913A 13-speed | 13 | manual | typical |
| Freightliner M916A1 | `freightliner_m916a1` | Allison HT740 4-speed | 4 | automatic | typical |
| Futom 7290RA | `futom_7290ra` | ZF Eccom 5.0 stepless | 23 | automatic | typical |
| GMC Brigadier 8000 | `gmc_8000` | Allison HT740 4-speed | 4 | automatic | typical |
| GMC MH9500 | `gmc_9500` | Fuller RTO-12513 13-speed (older) | 13 | manual | typical |
| Gor BY-4 | `gor_by4` | ZAZ-965A 4-speed | 4 | manual | typical |
| HIB Billert 1980 | `hib_billert_1980` | ZF S5-35 5-speed | 5 | manual | typical |
| HIB Billert M816 | `hib_billert_m816` | ZF 16S-130 Ecosplit double H | 16 | manual | typical |
| Hummer H2 | `hummer_h2` | GM 4L60/4L65E 4-speed | 4 | automatic | typical |
| International HX 520 | `international_hx_520` | Allison 4500 RDS/SP 6-speed | 6 | automatic | likely |
| International Loadstar 1700 | `international_loadstar_1700` | US medium truck 5-speed Clark 285V type | 5 | manual | typical |
| International Paystar 5070 | `international_paystar_5070` | Fuller RTO-12513 13-speed (older) | 13 | manual | typical |
| International Paystar 5600TS | `paystar_5600ts` | Fuller RTLO-18918B 18-speed | 18 | manual | typical |
| International Transtar 4070A | `international_transtar_4070a` | Fuller RTO-12513 13-speed (older) | 13 | manual | typical |
| Jangsu RX600 | `jangsu_rx600` | Dongfeng EQ2100 5-speed | 5 | manual | typical |
| Jeep CJ7 Renegade | `jeep_cj7_renegade` | Tremec T-176 4-speed | 4 | manual | likely |
| Jeep Wrangler | `jeep_wrangler` | NSG370 6-speed | 6 | manual | likely |
| Kenworth 963 | `kenworth_963` | Clark (Dana) powershift 7-speed | 7 | automatic | typical |
| Kenworth C500 | `kenworth_c500` | Allison 4500 RDS/SP 6-speed | 6 | automatic | typical |
| Kenworth T880 | `kenworth_t880` | Fuller RTLO-18918B 18-speed | 18 | manual | typical |
| Kenworth W990 | `kenworth_w990` | Fuller RTLO-18918B 18-speed | 18 | manual | typical |
| KHAN 317 Sentinel | `khan_317_sentinel` | Dymos 5-speed (UAZ Patriot) | 5 | manual | typical |
| KHAN 39 Marshall | `khan_39_marshall` | UAZ 4-speed | 4 | manual | typical |
| KHAN Lo4F | `khan_lo4f` | UAZ 4-speed | 4 | manual | typical |
| Kirovets K-700 | `kirovets_k700` | Kirovets K-700A/K-701 16/8 powershift | 16 | manual | likely |
| Kirovets K-7M | `kirovets_k7m` | Kirovets K-7M T7 16/8 powershift | 16 | + and - | typical |
| KOLOB 74760 | `kolob_74760` | Allison M6620 6-speed off-highway | 6 | automatic | typical |
| KOLOB 74941 | `kolob_74941` | Allison M6620 6-speed off-highway | 6 | automatic | typical |
| KRS 58 "Bandit" | `krs_58_bandit` | GAZ-66 4-speed | 4 | manual | typical |
| Land Rover Defender 110 | `land_rover_defender_110` | ZF 8HP76 8-speed | 8 | automatic | typical |
| Land Rover Defender 90 | `land_rover_defender_90` | Land Rover R380 5-speed | 5 | manual | likely |
| Mack Defense M917 | `mack_defense_m917` | Allison 4500 RDS/SP 6-speed | 6 | automatic | likely |
| Mack Pinnacle | `mack_pinnacle` | Mack T313 Maxitorque 13-speed | 13 | manual | typical |
| Mack TerraPro | `mack_terra_pro` | Allison 4500 RDS/SP 6-speed | 6 | automatic | typical |
| Mercedes 3850 | `mercedes_3850` | ZF 16S Ecosplit direct (TD) | 16 | manual | typical |
| Mercedes Mamute | `mercedes_mamute_1519` | ZF S6-80 6-speed | 6 | manual | typical |
| Mercedes-Benz Actros 3332 | `mercedes_benz_actros_6x6` | Mercedes-Benz G210-16 16-speed overdrive | 16 | manual | typical |
| Mercedes-Benz Zetros | `mercedes_benz_zetros_6x6` | Mercedes-Benz G131-9 9-speed (8 plus crawler) | 9 | manual | typical |
| Mercer K520 | `mercer_k520` | Berliet GBC 8 6-speed | 6 | manual | typical |
| Mercer R230 | `mercer_6x6r_230` | Berliet TBO 15 5-speed | 5 | manual | typical |
| MTB 8106 (Rock Grinder) | `mtb_8106` | Force G1-18 5-speed (Gurkha) | 5 | manual | typical |
| Navistar 5000-MV | `navistar_5000mv` | Allison 4500 6-speed with a lever | 6 | automatic | typical |
| Neo Falcon 2000 | `neo_falcon_2000` | Mahindra Bolero 5-speed | 5 | manual | typical |
| Pacific P12 | `pacific_p12w` | Allison CLBT 5960/6061 6-speed off-highway | 6 | automatic | typical |
| Pacific P16 | `pacific_p16` | Allison CLBT 5960/6061 6-speed off-highway | 6 | automatic | typical |
| Pacific P512 PF | `pacific_p512` | Fuller RTO-14615 15-speed overdrive | 15 | manual | typical |
| Padera STD-4 | `padera_std4` | ZF 16S Ecosplit overdrive (TO) 16S2220TO | 16 | manual | typical |
| PLAD 440 "BUDDY" | `plad_440` | ZF AK6-75-3 6-speed | 6 | manual | typical |
| PLAD 450 | `plad_450` | Allison CLBT 5960/6061 6-speed off-highway | 6 | automatic | typical |
| Rezvani Hercules 6x6 | `rezvani_hercules_6x6` | Chrysler 850RE (ZF 8HP) 8-speed | 8 | automatic | typical |
| Rezvani Tank | `rezvani_tank` | Chrysler 850RE (ZF 8HP) 8-speed | 8 | automatic | typical |
| Royal BM17 | `royal_bm17` | Fuller RT-14615 15-speed direct | 15 | manual | typical |
| Scout 800 | `international_scout_800` | IH T-45 (Warner T-18) 4-speed | 4 | manual | typical |
| Sleiter ST 816 "Elephant" | `sleiter_mfk816` | Clark (Dana) powershift 7-speed | 7 | automatic | typical |
| Sleiter ST 833 "Chimera" | `sleiter_st833_chimera` | Allison 4500 RDS/SP 6-speed | 6 | automatic | typical |
| Step 310E | `step_310e` | KamAZ-15 (154) 5-speed with front splitter | 10 | manual | likely |
| Step 33-64 "Crocodile" | `step_3364_crocodile` | ZIL-164/157 early 5-speed overdrive | 5 | manual | typical |
| Step 39331 "Pike" | `step_39331_pike` | ZIL-130 5-speed | 5 | manual | typical |
| Tatra 805 | `tatra_805` | Tatra 805 4-speed | 4 | manual | documented |
| Tatra FORCE T815-7 | `tatra_force_t815_7` | Allison 4500 RDS/SP 6-speed | 6 | automatic | documented |
| Tatra PHOENIX | `tatra_phoenix` | ZF 16S Ecosplit overdrive (TO) 16S2220TO | 16 | manual | likely |
| Tatra T813 | `tatra_t813` | Tatra 813 5-speed with splitter and reduction | 20 | manual | typical |
| Tayga 6436 | `tayga_6436` | YaMZ-238B 8-speed (4 x 2 range) | 8 | manual | typical |
| Tayga 6455B | `tayga_6455b` | YaMZ-236 5-speed | 5 | manual | likely |
| TUZ 108 "Warthog" | `tuz_108_warthog` | GAZ-3308 Sadko 5-speed | 5 | manual | typical |
| TUZ 16 "Actaeon" | `tuz_16_actaeon` | GAZ-66 4-speed | 4 | manual | likely |
| TUZ 166 | `tuz_166` | GAZ-69 3-speed | 3 | manual | typical |
| TUZ 420 "Tatarin" | `tuz_420_tatarin` | KamAZ-14 (144) 5-speed | 5 | manual | likely |
| Voron AE-4380 | `voron_ae4380` | YaMZ-236U 5-speed Ural layout | 5 | manual | likely |
| Voron D-53233 | `voron_d53233` | YaMZ-236U 5-speed Ural layout | 5 | manual | typical |
| Voron G-5352 | `voron_g5352` | YaMZ-238 8-speed (4 x 2 range) | 8 | manual | typical |
| Voron Grad | `voron_grad` | YaMZ-0905/1105 5-speed | 5 | manual | typical |
| Western Star 47X NF 1424 | `western_star_nf1424` | Detroit DT12 12-speed overdrive vocational | 12 | automatic | typical |
| Western Star 47X NF 1430 | `western_star_nf1430` | Detroit DT12 12-speed overdrive vocational | 12 | automatic | typical |
| Western Star 49X | `western_star_49x` | Detroit DT12 12-speed overdrive vocational | 12 | automatic | typical |
| Western Star 57X | `western_star_57x` | Detroit DT12 12-speed overdrive vocational | 12 | automatic | typical |
| Western Star 6900 TwinSteer | `ws_6900xd_twin` | Fuller RTLO-18918B 18-speed | 18 | manual | likely |
| Western Star 6900XD | `western_star_6900xd` | Fuller RTLO-18918B 18-speed | 18 | manual | likely |
| White Western Star 4964 | `ws_4964_white` | Fuller RTO-12513 13-speed (older) | 13 | manual | typical |
| Wortek 250T | `wortek_250t` | Thornycroft Antar 4-speed with 3-speed auxiliary | 12 | manual | typical |
| YAR 87 | `yar_87` | GAZ Gazelle 5-speed | 5 | manual | typical |
| ZiKZ 5368 | `zikz_5368` | YaMZ-236 5-speed | 5 | manual | likely |
| ZiKZ 566A | `zikz_566a` | YaAZ/MAZ-200 5-speed | 5 | manual | typical |
| ZiKZ 605R | `zikz_605r` | MAZ-537/543 3-speed planetary hydromechanical | 3 | automatic | typical |
| ZiKZ 612H | `zikz_612h_mastodont` | MAZ-537/543 3-speed planetary hydromechanical | 3 | automatic | typical |

## Gearboxes for your file

| Gearbox | Its id | Gears |
|---|---|---|
| Allison 1000/1750 6-speed | `allison_1000` | 6 |
| Allison 4500 6-speed with a lever | `allison_4500_lever` | 6 |
| Allison 4500 RDS/SP 6-speed | `allison_4500` | 6 |
| Allison 4700 SP 7-speed | `allison_4700` | 7 |
| Allison CLBT 5960/6061 6-speed off-highway | `allison_clbt5960` | 6 |
| Allison CLT/CLBT 750 and 754 5-speed | `allison_clbt750` | 5 |
| Allison HT740 4-speed | `allison_ht740` | 4 |
| Allison M6620 6-speed off-highway | `allison_6620` | 6 |
| Allison MT654CR 5-speed | `allison_mt654cr` | 5 |
| Berliet GBC 8 6-speed | `berliet_gbc8` | 6 |
| Berliet TBO 15 5-speed | `berliet_tbo_5` | 5 |
| Caterpillar 745C CX38 9-speed powershift | `cat_745c_9` | 9 |
| Caterpillar 770G 7-speed powershift | `cat_770g_7` | 7 |
| Caterpillar CX31 6-speed | `cat_cx31` | 6 |
| Caterpillar TH357D 6-speed powershift | `cat_th357_6` | 6 |
| Chrysler 850RE (ZF 8HP) 8-speed | `zf_850re` | 8 |
| Clark (Dana) powershift 7-speed | `dana_powershift_7` | 7 |
| Detroit DT12 12-speed overdrive vocational | `detroit_dt12v` | 12 |
| Dongfeng EQ2100 5-speed | `dongfeng_eq2100` | 5 |
| Dymos 5-speed (UAZ Patriot) | `dymos_t5` | 5 |
| Force G1-18 5-speed (Gurkha) | `force_g1_18` | 5 |
| Ford 10R140 TorqShift 10-speed | `ford_10r140` | 10 |
| Fuller RT-14610 10-speed direct | `eaton_rt_14610` | 10 |
| Fuller RT-14615 15-speed direct | `eaton_rt_14615` | 15 |
| Fuller RTLO-16913A 13-speed | `eaton_rtlo_16913a` | 13 |
| Fuller RTLO-18918B 18-speed | `eaton_rtlo_18918b` | 18 |
| Fuller RTO-12513 13-speed (older) | `eaton_rto_12513` | 13 |
| Fuller RTO-14610 10-speed overdrive | `eaton_rto_14610` | 10 |
| Fuller RTO-14615 15-speed overdrive | `eaton_rto_14615` | 15 |
| GAZ Gazelle 5-speed | `gaz_gazelle_5` | 5 |
| GAZ-3308 Sadko 5-speed | `gaz_3308_5` | 5 |
| GAZ-66 4-speed | `gaz_66` | 4 |
| GAZ-69 3-speed | `gaz_69_3` | 3 |
| GM 4L60/4L65E 4-speed | `gm_4l60` | 4 |
| GM SM420 4-speed | `gm_sm420` | 4 |
| GM SM465 4-speed with 2-speed axle | `gm_sm465_2` | 8 |
| IH T-45 (Warner T-18) 4-speed | `ih_t45` | 4 |
| John Deere 1210E hydrostatic 2 ranges | `jd_forwarder_hst` | 2 |
| John Deere e23 PowerShift | `jd_e23` | 23 |
| KamAZ-14 (144) 5-speed | `kamaz_14` | 5 |
| KamAZ-15 (154) 5-speed with front splitter | `kamaz_15` | 10 |
| Kirovets K-700A/K-701 16/8 powershift | `kirovets_16_8` | 16 |
| Kirovets K-7M T7 16/8 powershift | `kirovets_t7` | 16 |
| Land Rover R380 5-speed | `lr_r380` | 5 |
| Mack mDRIVE HD 12-speed direct | `mack_mdrive_hd` | 12 |
| Mack T313 Maxitorque 13-speed | `mack_t313` | 13 |
| Mahindra Bolero 5-speed | `mahindra_5` | 5 |
| MAZ-537/543 3-speed planetary hydromechanical | `maz_gmp_3` | 3 |
| Mercedes-Benz G131-9 9-speed (8 plus crawler) | `mb_g131_9` | 9 |
| Mercedes-Benz G210-16 16-speed overdrive | `mb_g210_16` | 16 |
| NSG370 6-speed | `jeep_nsg370` | 6 |
| Peugeot BA7 5-speed (UMM Alter II) | `peugeot_ba7` | 5 |
| Scammell RV30 8-speed semi-automatic | `scammell_rv30` | 8 |
| Tatra 805 4-speed | `tatra_805` | 4 |
| Tatra 813 5-speed with splitter and reduction | `tatra_813` | 20 |
| Thornycroft Antar 4-speed with 3-speed auxiliary | `thornycroft_4x3` | 12 |
| Tremec T-176 4-speed | `jeep_t176` | 4 |
| UAZ 4-speed | `uaz_4` | 4 |
| US medium truck 5-speed Clark 285V type | `us_medium_5` | 5 |
| Valmet 1502 16-speed tractor box | `valmet_1502` | 16 |
| VAZ-2121 4-speed | `vaz_2121_4` | 4 |
| YaAZ/MAZ-200 5-speed | `yaaz_204` | 5 |
| YaMZ-0905/1105 5-speed | `yamz_1105` | 5 |
| YaMZ-236 5-speed | `yamz_236` | 5 |
| YaMZ-236U 5-speed Ural layout | `yamz_236_ural` | 5 |
| YaMZ-238 8-speed (4 x 2 range) | `yamz_238` | 8 |
| YaMZ-238B 8-speed (4 x 2 range) | `yamz_238b` | 8 |
| YaMZ-239 9-speed (5 + 4 range) | `yamz_239` | 9 |
| ZAZ-965A 4-speed | `zaz_965` | 4 |
| ZF 16S Ecosplit direct (TD) | `zf_16s_td` | 16 |
| ZF 16S Ecosplit overdrive (TO) 16S2220TO | `zf_16s_to` | 16 |
| ZF 16S-130 Ecosplit double H | `zf_16s_130` | 16 |
| ZF 8HP76 8-speed | `zf_8hp76` | 8 |
| ZF 9S1310 9-speed (8 plus crawler) | `zf_9s1310` | 9 |
| ZF AK6-75-3 6-speed | `zf_ak6_75` | 6 |
| ZF Eccom 5.0 stepless | `zf_eccom` | 23 |
| ZF S5-35 5-speed | `zf_s5_35` | 5 |
| ZF S6-80 6-speed | `zf_s6_80` | 6 |
| ZIL-130 5-speed | `zil_130` | 5 |
| ZIL-164/157 early 5-speed overdrive | `zil_164` | 5 |
