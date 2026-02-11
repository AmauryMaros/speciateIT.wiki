## **Installation Guide**

The installation is performed using the **terminal**.

### **1. Open the Terminal**

* **macOS**
  Open **Spotlight Search** (`Cmd + Space`), type **Terminal**, and press **Enter**.

* **Linux**
  Open the terminal from your applications menu

---

### **2. Choose the Installation Directory**

Navigate to the directory where you want to install the tool (for example, your `Documents` folder):

```bash
# Adjust the path accordingly to your setup
cd ~/Documents
```

---

### **3. Clone the Repository**

Download the repository from GitHub:

```bash
git clone https://github.com/ravel-lab/speciateIT.git
```

---

### **4. Navigate to the Project Directory**

```bash
cd speciateIT
```

---

### **5. Run the Installation Script**

```bash
./install.sh
```

You should see this output if no errors are raised:
```
speciateIT % ./install.sh
Fetching file list from Figshare...
Downloading vSpeciateIT_V3V4.zip ...
Unzipping vSpeciateIT_V3V4.zip ...
Downloading vSpeciateIT_V4V4.zip ...
Unzipping vSpeciateIT_V4V4.zip ...
Downloading vSpeciateIT_V1V3.zip ...
Unzipping vSpeciateIT_V1V3.zip ...
Downloading vSpeciateIT_V1V9.zip ...
Unzipping vSpeciateIT_V1V9.zip ...
Download + unzip complete.
OS: macosx
Installation complete. You can now run a test with:
  classify -d vSpeciateDB_models/vSpeciateIT_V3V4 -i test.fasta -o test
```

---

### **6. Test your installation**

You can test your installation with:

```bash
classify -d vSpeciateDB_models/vSpeciateIT_V3V4 -i test.fasta -o test
```
A `test` folder should have been created in the `speciateIT` directory with the following file: `MC_order7_results.txt`.
```
ASV1	Lactobacillus_iners	0.970448	46
ASV2	Lactobacillus_crispatus	0.974891	46
ASV3	Lactobacillus_mulieris	0.976813	46
ASV4	Ca_Lachnocurva_vaginae	0.969937	185
ASV5	Gardnerella_vaginalis	0.974747	27
ASV6	Lactobacillus_crispatus	0.965220	46
ASV7	Lactobacillus_iners	0.973368	46
ASV8	Fannyhessea_vaginae	0.984829	24
ASV9	Sneathia_sanguinegens	0.984717	20
ASV10	Megasphaera_lornae	0.973400	27
```
---