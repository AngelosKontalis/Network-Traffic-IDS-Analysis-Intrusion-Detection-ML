# Network-Traffic-IDS-Analysis-Intrusion-Detection-ML

# Intrusion Detection System (IDS) using Machine Learning

Αυτό το project υλοποιήθηκε στα πλαίσια πανεπιστημιακής άσκησης με χρήση Python.  
Χρησιμοποιεί το dataset **TII-SSRC-23** από το Kaggle για την ανάλυση κυκλοφορίας δικτύου και την ανάπτυξη μοντέλου ανίχνευσης εισβολών.

# Σύνολο Δεδομένων
- **Πηγή**: [Kaggle - TII-SSRC-23](https://www.kaggle.com/datasets/daniaherzalla/tii-ssrc-23)  
- Το dataset περιλαμβάνει χαρακτηριστικά πακέτων δικτύου και ετικέτες (Label) που δηλώνουν αν η κυκλοφορία είναι **κανονική** ή **κακόβουλη**.  

# Υλοποίηση
- **Εργαλείο**: Python 3.x  
- **Βιβλιοθήκες**: pandas, numpy, matplotlib, seaborn, scikit-learn, tensorflow/keras  

### Ερωτήματα
1. **Εξερεύνηση δεδομένων (EDA)**  
   - Έλεγχος στηλών, τύπων δεδομένων, περιγραφικά στατιστικά.  
   - Γραφικές αναπαραστάσεις (histograms, boxplots, heatmaps).  

2. **Μείωση Δεδομένων**  
   - Μείωση γραμμών με sampling.  
   - Μείωση διαστάσεων με κατάλληλες τεχνικές.  

3. **Κατασκευή Μοντέλου**  
   - Εκπαίδευση μοντέλου κατηγοριοποίησης (π.χ. Neural Network).  
   - Αξιολόγηση μετρικών (accuracy, precision, recall, f1-score).  

# Αποτελέσματα
- Δημιουργία δειγμάτων και αναπαραστάσεων.  
- Σύγκριση αποτελεσμάτων μοντέλων.  
- Συμπεράσματα για την αποτελεσματικότητα του IDS.  

# Οδηγίες Εκτέλεσης
1. Κάνε clone το repo:
   ```bash
   git clone https://github.com/username/repo-name.git
   cd repo-name
