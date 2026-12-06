Pentru un scenariu trebuie precizat:
- setul de date folosit - denumire, sursa (ref/link), nr de exemple, distributia pe clase, distributia pe (train, valid, test) etc.
- modelul (arhitectura, parametrii, setup-ul de antrenare)


la folosirea unui model pre-trained trebuie:
- precizat setul de date folosit pt pre-training (de autorii acelui model pretrained)
- precizat repo-ul de unde s-au preluat weight-urile acelui model pre-trained
- verificat ca inputul pe care se aplica modelul are dimensiune valida (daca de ex modelul a fost pre-antrenat pe imagini de 1 x 224 x 224, sa fie folosit pe imagini tot de dimensiune 1 x 224 x 224)

Cand se face un split de date (in training-validation-test),  trebuie evitat "data leakage=ul" (de ex. la problemele medicale split-ul trebuie sa fie la nivel de pacient (in cazul in care pt un pacient exista mai multe observatii/date)).

La antrenarea unui model trebuie:
- precizat setupul (algoritmul, parametrii, hyper-parametrii, loss-ul folositi pt optimizare)
- trebuie urmarita convergenta atat pe train, cat si pe validation
- trebuie raportate metricile de performanta atat pe training, cat si pe validation si test

La testarea unui model trebuie:
- precizat clar cum s-a facut trainingul acelui model
- ce rezultate se obtin pe setul de date (atat metrici de performanta, cat si probabilitati, labels si vizualizari efective ale perechilor (input, outputPrezis) )
