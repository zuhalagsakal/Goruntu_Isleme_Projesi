
# Mikroskobik Goruntulerde Hucre Sayimi

## Proje Amaci
Klasik goruntu isleme yontemleriyle
hucre segmentasyonu ve sayimi.

## Veri Seti
Fluo-N2DH-GOWT1
https://celltrackingchallenge.net/2d-datasets/

## Random Seed
29042

## Kurulum
pip install -r requirements.txt

## Calistirma
Veri setini data klasorune yerlestirin.
Jupyter Notebook ortaminda main.ipynb
dosyasini sirayla calistirin.

## Nihai Pipeline
P1 - Fixed Threshold 20
Closing ve Opening, kernel 5x5
Watershed threshold 0.2

## Sonuc Dosyalari
selected_frames.csv: Secilen kareler
experiments.csv: Deney sonuclari
validation_results.csv: Dogrulama
final_pipeline.json: Parametreler
test_predictions.csv: Test tahminleri
test_results.csv: Test sonuclari

## Sinirlamalar
Test oncesi ayri GitHub kilitleme
commit kaydi olusturulmamistir.
