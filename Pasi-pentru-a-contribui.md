### Pasi pentru a contribui

Mai jos detaliez pasii pentru a contribui la proiect

1. sursa principala din care ne inspiram deocamdata e [legislatia de pe Ministerul Justitiei](http://legislatie.just.ro/)
2. din meniul de jos ne alegem un domeniu mai mare, de exemplu ["Noul Cod Civil"](http://legislatie.just.ro/Public/DetaliiDocumentAfis/109883)
3. avem in meniul din stanga "Forme act" in care avem "Forma consolidata" si "Forma de baza"
4. in repository (legislatia-romaniei) creem un branch nou cu un nume simplu (exemplu codul-civil) si primul commit il facem cu un fisier TXT cu Forma Printabila la "Forma de baza" ( [ca asta pentru Noul Cod Civil](http://legislatie.just.ro/Public/FormaPrintabila/00000G2RH76KI5SJK8O2JNM4X60CAYF5) ) pentru ca e prietenoasa pentru "diff-uri"
5. ne intoarcem la "Forma consolidata" si din "istoric consolidari" alegem cea mai recenta modificare; ar trebui sa vedem prin document anumite texte de culoarea albastra, urmate de "-------------" si mentiunea legata de unde a fost modificata (in care lege)
6. dupa ce ne asiguram ca avem legile care modifica respectivul articol, facem pentru fiecare lege un commit

Fiecare commit ar trebui ca contina:
- un fiser TXT cu titlul actului care modifica (spre exemplu "LEGE nr. 138 din 15 octombrie 2014.txt")
- o linie in fisierul "Modificari aduse <actului la care lucram>" in care adaugam titlu actului care modifica si un link catre respectivul act pe siteul Ministerului Justitiei
- modificarile pe care acest act (si doar acest act) aduce formei de baza a actului pe care-l documentam

Detalii legate de commitul in sine:
- Gitul face diferenta intre author si commiter. numele si data commiterului nu avem cum sa o schimbam fara sa schimbam configul global Git, dar ce putem face e sa schimbam numele si data autorului
- eu folosesc Git Extensions pentru vizualizare mai usoara a arborelui (merge oricare) dat commitul in sine il fac din command line folosint commandata de genul asta: `git commit -m "ORDONANŢĂ DE URGENŢĂ nr. 18 din 18 mai 2016" --author="Guvern <info@guvern.ro>" --date="18.05.2016"` 
- `--author` trebe sa contina un string de forma "Nume <email>" spre exemplu "Parlament <info@parlament.ro>" "Guvern <info@guvern.ro>" (nota: mailurile nu sunt reale, sunt folosite doar de umplutura)
- `--date` trebe sa contina un string cu data de forma "DD.MM.YYYY", utila pentru cand ne uitam la arbore si vedem toate modificarile cu "9 years ago" "4 days ago" etc.
- la `-m` (mesajul commitului) ar fi bine sa punem mai multe detalii, dar arata ciudat din linia de comanda asa ca eu obisnuiesc sa intru in Git GUI Client si sa dau "Ammend last commit" in care mai adaug semnatura actului, spre exemplu Presedintele Camerei Deputatilor si Presedintele senatului pentru lege, Prim-ministru si ministrii semnatar pentru ordonante de urgenta etc (gasesti pe oamenii implicati la sfarsitul documentului)

Pentru exemple, branchu-ul "codul-penal" e la dispozitia voastra.