# Predikcija kategorije proizvoda na osnovu naslova

## Opis projekta

Cilj ovog projekta je razvoj modela mašinskog učenja koji predviđa kategoriju proizvoda na osnovu njegovog naziva (Product Title).

## Dataset

Dataset sadrži više od 30.000 proizvoda i uključuje:

* Product Title
* Category Label
* ostale pomoćne kolone

## Korišteni modeli

* SGDClassifier
* Complement Naive Bayes

## Feature engineering

Dodate karakteristike:

* broj karaktera
* broj riječi
* broj cifara
* prisustvo cifara
* broj specijalnih znakova
* dužina najduže riječi

## Evaluacija

Model je evaluiran pomoću:

* Accuracy
* Classification Report
* Confusion Matrix

## Struktura projekta

* train_model.py – treniranje i čuvanje modela
* predict_category.py – interaktivno predviđanje
* notebooks/ – analiza i razvoj modela
* models/ – sačuvan model
* reports/ – evaluacija modela

## Pokretanje projekta

Instalacija:
pip install -r requirements.txt

Treniranje modela:
python train_model.py

Predikcija:
python predict_category.py

## Primjeri

* iphone 7 32gb gold → Mobile Phones
* kenwood k20mss15 solo → Microwaves
* bosch wap28390gb → Washing Machines
