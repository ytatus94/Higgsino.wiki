Welcome to the Higgsino wiki!

The NUHM2 Higgsino study

---

* The Indico page of Higgsino Working Group: 
[https://indico.cern.ch/category/3818/](https://indico.cern.ch/category/3818/)
  * Meeting time: Monday at 2pm.
  * [JIRA](https://its.cern.ch/jira/projects/HIGGSINO/issues/HIGGSINO-28?filter=allopenissues)
  * EB meeting: [1st](https://indico.cern.ch/event/645489/), [2nd](https://indico.cern.ch/event/648343/)
  * [Internal note](https://cds.cern.ch/record/2235272)
  * [Unblinding results](https://its.cern.ch/jira/browse/HIGGSINO-46)
  * [SUSY approval](https://indico.cern.ch/event/658796/)
  * [Joana's talk](https://indico.cern.ch/event/579467/contributions/2645956/attachments/1486142/2307852/CompressedPostFAR_JMM_300617.pdf)
  * Sheena's talk
* The common framework
  * [Discussion](https://indico.cern.ch/event/610940/)
  * [Joey's talk](https://indico.cern.ch/event/610949/contributions/2563784/attachments/1448277/2232107/2017-04-24_Framework_and_Ntuple_Updates.pdf)
  * [SVN](https://gitlab.cern.ch/atlas-phys-susy-higgsino/SusySkimHiggsino)
  * The common ntuple maker relies on the [SusySkimMaker](https://gitlab.cern.ch/SusySkimAna/SusySkimMaker)
* The common ntuples:
  * JIRA ticket for the production notification: [https://its.cern.ch/jira/browse/HIGGSINO-16](https://its.cern.ch/jira/browse/HIGGSINO-16)
  * The common ntuples are downloaded to
    * ouhep04@cern: `/UserDisk2/yushen/Higgsino`
    * ouhep05@nhn: `/raid05/atlas/data/Higgsino`
  * [Spreadsheet](https://docs.google.com/spreadsheets/d/15gDZOmVWXdwX_1LQgPdSk_EhdbcNeFzuqZK12Wm7HHI/edit#gid=0) for cutflow comparison
* Discussion of Interpretations for Compressed Paper: [https://its.cern.ch/jira/browse/HIGGSINO-24](https://its.cern.ch/jira/browse/HIGGSINO-24)
* Discussion of NUHM2: [https://its.cern.ch/jira/browse/HIGGSINO-28](https://its.cern.ch/jira/browse/HIGGSINO-28)
42 and 45 also need to read
---

* Truth study
  * [SimpleAnalysis](https://gitlab.cern.ch/atlas-phys-susy-wg/SimpleAnalysis) from SUSY WG
  * [SimpleAnalysis](https://gitlab.cern.ch/atlas-phys-susy-higgsino/SimpleAnalysis) from higgsino (Jesse Liu)

* Chris' test samples: `/afs/cern.ch/work/w/walker/public/Abe.01/`

---

* Pat's presentation in the Higgsino working group kick off meeting (20160711): [https://indico.cern.ch/event/544559/contributions/2240365/attachments/1307337/1954512/Oklahoma_plans.pdf](https://indico.cern.ch/event/544559/contributions/2240365/attachments/1307337/1954512/Oklahoma_plans.pdf)
* Baer's paper: [https://arxiv.org/abs/1604.07438](https://arxiv.org/abs/1604.07438)
* Baer's talk at SUSY16 conference: [https://indico.cern.ch/event/443176/contributions/2195542/attachments/1303038/1946804/SUSY2016.pdf](https://indico.cern.ch/event/443176/contributions/2195542/attachments/1303038/1946804/SUSY2016.pdf)
* Judita's presentation:
  * [20170424](https://indico.cern.ch/event/610949/contributions/2566984/attachments/1448261/2232347/NUHM2_Higgsino.pdf)
  * [20170522](https://indico.cern.ch/event/637731/contributions/2601649/attachments/1463775/2261979/NUHM2_Interpretation.pdf)
  * [20170717](https://indico.cern.ch/event/637739/contributions/2663804/attachments/1493904/2323406/NUHM2_Validation.pdf)
  * [20170814](https://indico.cern.ch/event/655274/contributions/2691216/attachments/1507932/2350235/nuhm2-20170814-1-1.pdf)
  * [20170904](https://indico.cern.ch/event/655277/contributions/2710274/attachments/1517711/2369844/NUHM2_UL.pdf)
  * [20170925](https://indico.cern.ch/event/655280/contributions/2733033/attachments/1529277/2392817/NUHM2_UL_MCProd.pdf)

---

* 20170424
  * I request SUSY16 with p2952 for NUHM2. 
  * Here is the JIRA ticket:
[https://its.cern.ch/jira/browse/ATLSUSYDPD-879?filter=-2](https://its.cern.ch/jira/browse/ATLSUSYDPD-879?filter=-2)
  * I confirmed with Joey that p2952 is the current tag they are using now.
* 20170502
  * The train for SUSY16 p2952: [https://prodtask-dev.cern.ch/prodtask/task_table/#/?time_period=all&task_type=production&request=11931](https://prodtask-dev.cern.ch/prodtask/task_table/#/?time_period=all&task_type=production&request=11931)
  * The SUSY16 p2952 are downloaded to
    * ouhep04@cern: `/UserDisk2/yushen/NUHM2/SUSY_DAOD/p2952`
    * ouhep05@nhn: `/raid05/atlas/data/NUHM2/SUSY_DAOD/p2952`
  * The list of dataset
    `mc15_13TeV.370617.MGPy8EG_A14N23LO_NUHM2_m12_300_weak.merge.DAOD_SUSY16.e4209_a766_a821_r7676_p2952`
    `mc15_13TeV.370618.MGPy8EG_A14N23LO_NUHM2_m12_350_weak.merge.DAOD_SUSY16.e4209_a766_a821_r7676_p2952`
    `mc15_13TeV.370619.MGPy8EG_A14N23LO_NUHM2_m12_400_weak.merge.DAOD_SUSY16.e4209_a766_a821_r7676_p2952`
    `mc15_13TeV.370619.MGPy8EG_A14N23LO_NUHM2_m12_400_weak.merge.DAOD_SUSY16.e4209_s2608_r7772_r7676_p2952`
    `mc15_13TeV.370620.MGPy8EG_A14N23LO_NUHM2_m12_500_weak.merge.DAOD_SUSY16.e4209_a766_a821_r7676_p2952`
    `mc15_13TeV.370621.MGPy8EG_A14N23LO_NUHM2_m12_600_weak.merge.DAOD_SUSY16.e4209_a766_a821_r7676_p2952`
    `mc15_13TeV.370622.MGPy8EG_A14N23LO_NUHM2_m12_700_weak.merge.DAOD_SUSY16.e4209_a766_a821_r7676_p2952`
    `mc15_13TeV.370623.MGPy8EG_A14N23LO_NUHM2_m12_800_weak.merge.DAOD_SUSY16.e4209_a766_a821_r7676_p2952`

---

* 20170518
  * Request the TRUTH3 derivation
    * The train for TRUTH3 derivation: [https://prodtask-dev.cern.ch/prodtask/task_table/#/?time_period=all&task_type=production&request=12254](https://prodtask-dev.cern.ch/prodtask/task_table/#/?time_period=all&task_type=production&request=12254)
  * The list of the dataset:
    `mc15_13TeV.370617.MGPy8EG_A14N23LO_NUHM2_m12_300_weak.evgen.EVNT.e4209`
    `mc15_13TeV.370618.MGPy8EG_A14N23LO_NUHM2_m12_350_weak.evgen.EVNT.e4209`
    `mc15_13TeV.370619.MGPy8EG_A14N23LO_NUHM2_m12_400_weak.evgen.EVNT.e4209`
    `mc15_13TeV.370620.MGPy8EG_A14N23LO_NUHM2_m12_500_weak.evgen.EVNT.e4209`
    `mc15_13TeV.370621.MGPy8EG_A14N23LO_NUHM2_m12_600_weak.evgen.EVNT.e4209`
    `mc15_13TeV.370622.MGPy8EG_A14N23LO_NUHM2_m12_700_weak.evgen.EVNT.e4209`
    `mc15_13TeV.370623.MGPy8EG_A14N23LO_NUHM2_m12_800_weak.evgen.EVNT.e4209`
  * The official productions:
    * ouhep04@cern: `/UserDisk2/yushen/NUHM2/SUSY_DAOD/TRUTH3`
    * ouhep05@nhn: `/raid05/atlas/data/NUHM2/SUSY_DAOD/TRUTH3`
  * My private productions:
    * ouhep05@nhn: `/home/shen/raid05/Higgsino/TRUTH3_DAOD/`
    * I sent my private productions to Judita because the official productions are not ready at that time.

---

* 20170523
  * The list of evgen log files
    `mc15_13TeV.370617.MGPy8EG_A14N23LO_NUHM2_m12_300_weak.evgen.log.e4209`
    `mc15_13TeV.370618.MGPy8EG_A14N23LO_NUHM2_m12_350_weak.evgen.log.e4209`
    `mc15_13TeV.370619.MGPy8EG_A14N23LO_NUHM2_m12_400_weak.evgen.log.e4209`
    `mc15_13TeV.370620.MGPy8EG_A14N23LO_NUHM2_m12_500_weak.evgen.log.e4209`
    `mc15_13TeV.370621.MGPy8EG_A14N23LO_NUHM2_m12_600_weak.evgen.log.e4209`
    `mc15_13TeV.370622.MGPy8EG_A14N23LO_NUHM2_m12_700_weak.evgen.log.e4209`
    `mc15_13TeV.370623.MGPy8EG_A14N23LO_NUHM2_m12_800_weak.evgen.log.e4209`
  * The log files are downloaded to
    * ouhep04@cern: `/UserDisk2/yushen/NUHM2/evgen`
    * ouhep05@nhn: `/raid05/atlas/data/NUHM2/evgen`

---

* [MadGraph5_aMC](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/MadGraph5aMCatNLOForAtlas)
* Higgsino simplified model [MadGraphControl](https://svnweb.cern.ch/trac/atlasoff/browser/Generators/MC15JobOptions/trunk/common/MadGraph/MadGraphControl_SimplifiedModel_higgsino.py)
* [Cross section](https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/trunk/data/mc15_13TeV/MGPy8EG_A14N23LO_Higgsino_2L.txt) file
* [SLHA](https://svnweb.cern.ch/trac/atlasoff/browser/Generators/MC15JobOptions/trunk/susycontrol/param_card.SM.C1N1.N2_ZN1.dat) file

---

* MC production request: [ATLMCPROD-4894](https://its.cern.ch/jira/browse/ATLMCPROD-4894)
* MC production [train](https://prodtask-dev.cern.ch/prodtask/inputlist_with_request/13302/)

---

Wino/bino interpretation
* [https://gitlab.cern.ch/atlas-phys-susy-higgsino/SusySkimHiggsino/blob/master/Root/HiggsinoSelector.cxx#L1521](https://gitlab.cern.ch/atlas-phys-susy-higgsino/SusySkimHiggsino/blob/master/Root/HiggsinoSelector.cxx#L1521)
* [https://gitlab.cern.ch/atlas-phys-susy-higgsino/SusySkimHiggsino/blob/master/Root/HiggsinoSelector.cxx#L1545](https://gitlab.cern.ch/atlas-phys-susy-higgsino/SusySkimHiggsino/blob/master/Root/HiggsinoSelector.cxx#L1545)

---

Common ntuple v1.8 samples for reweigting
* `MGPy8EG_A14N23LO_SM_Higgsino_140_100_2LMET50_MadSpin_SusySkimHiggsino_v1.8b_SUSY16_tree_NoSys.root`
* `MGPy8EG_A14N23LO_SM_Higgsino_160_100_2LMET50_MadSpin_SusySkimHiggsino_v1.8b_SUSY16_tree_NoSys.root`
* `MGPy8EG_A14N23LO_SM_Higgsino_170_150_2LMET50_MadSpin_SusySkimHiggsino_v1.8b_SUSY16_tree_NoSys.root`
* `MGPy8EG_A14N23LO_SM_Higgsino_190_150_2LMET50_MadSpin_SusySkimHiggsino_v1.8b_SUSY16_tree_NoSys.root`

---

SUSY16 and TRUTH3 request for new NUHM2 samples
* Requests: [ATLSUSYDPD-1019](https://its.cern.ch/jira/browse/ATLSUSYDPD-1019)
* Trains: [train 1](https://prodtask-dev.cern.ch/prodtask/task_table/#/?time_period=all&task_type=production&request=13441), [train 2](https://prodtask-dev.cern.ch/prodtask/task_table/#/?time_period=all&task_type=production&request=13442), [train 3](https://prodtask-dev.cern.ch/prodtask/task_table/#/?time_period=all&task_type=production&request=13543)