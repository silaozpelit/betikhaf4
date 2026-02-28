# betikhaf4
Sıla ÖZPELİT
program.py
tarih='09.02.2025'
date=tarih.split('.')
print(date[0])
for i in date:
    print(i)

dizim=['An- kara','İstan- bul','İz - mir']

def duzgunlestir(arr):
#for i in dizim:
  for i in arr:
    x=(i.split('-'))
    isim=''
    for parca in x:
        isim+=(parca.strip())
    print('======')
    print(isim)

#duzgunlestir(dizim)

program2.py
from program import*

iller=[
dizim=['An- kara','İstan- bul','İz - mir','Es          kişehir','Kay---seri']

duzgunlestir[iller]
