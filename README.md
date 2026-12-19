# Praktika

Bu qovluq git-də izlənmir (`.git/info/exclude`), ona görə `git pull` burada heç nəyi pozmur.

| Qovluq | Nə saxlanır | Ad nümunəsi |
|---|---|---|
| `dersler/` | Dərs dəftərini sıfırdan özün yenidən yazdığın notebook-lar (A xətti) | `2026-12-04_pandas.ipynb` |
| `tapsiriqlar/` | `module*/..._exercises.md` faylının həlləri (B xətti) | `1.1.ipynb`, `2.2.1.ipynb` |
| `layiheler/` | Bank, streamlit kimi layihələri öz başına yazdığın versiyalar | `bank/` |
| `kohne_isler/` | Müəllimin fayllarında etdiyin köhnə dəyişikliklərin surəti (06.12.2026) | — |

Qaydalar:
- Müəllimin `notebooks/` faylında işləmə. Lazım olanı buraya köçür və burada yaz.
- Data faylları (məs. `car-sales.csv`) müəllimin paylaşdığı Dropbox `data/files` qovluğundadır. Onları `../data/files/`-a qoy, notebook-da isə nisbi yoldan istifadə et:
  `Path('../../data/files/car-sales.csv')`
