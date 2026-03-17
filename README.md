# OOP da `setattr`, `getattr` va boshqa funksiyalar

## 📌 Kirish

---

## 🔹 `setattr()` funksiyasi

### Vazifasi:

Obyektga yangi atribut qo‘shadi yoki mavjud atribut qiymatini o‘zgartiradi.

### Sintaksis:

```python
setattr(object, name, value)
```

### Misol:

```python
class Talaba:
    pass

t = Talaba()

setattr(t, "ism", "Ali")
setattr(t, "yosh", 20)

print(t.ism)   # Ali
print(t.yosh)  # 20
```

### Qachon ishlatiladi?

* Atribut nomi oldindan noma’lum bo‘lsa
* API yoki JSON ma’lumotlardan obyekt yaratishda

---

## 🔹 `getattr()` funksiyasi

### Vazifasi:

Obyektdan atribut qiymatini olish

### Sintaksis:

```python
getattr(object, name, default)
```

### Misol:

```python
print(getattr(t, "ism"))
```

Default qiymat bilan:

```python
print(getattr(t, "kurs", 1))  # 1
```

### Qachon ishlatiladi?

* Atribut mavjudligi aniq bo‘lmaganda
* Xatolikdan qochish uchun

---

## 🔹 `hasattr()` funksiyasi

### Vazifasi:

Obyektda atribut bor yoki yo‘qligini tekshiradi

### Misol:

```python
print(hasattr(t, "ism"))   # True
print(hasattr(t, "kurs"))  # False
```

### Qachon ishlatiladi?

* Tekshiruvlar uchun
* Dinamik kod yozishda

---

## 🔹 `delattr()` funksiyasi

### Vazifasi:

Obyektdan atributni o‘chiradi

### Misol:

```python
delattr(t, "yosh")

print(hasattr(t, "yosh"))  # False
```

---

## 🔹 `__dict__`

### Vazifasi:

Obyekt atributlarini dictionary ko‘rinishida qaytaradi

### Misol:

```python
print(t.__dict__)
# {'ism': 'Ali'}
```

### Qachon ishlatiladi?

* Debug qilish
* JSON ga o‘tkazish

---

## 🔹 `vars()` funksiyasi

### Vazifasi:

`__dict__` bilan bir xil ishlaydi

```python
print(vars(t))
```

---

## 🔹 `dir()` funksiyasi

### Vazifasi:

Obyekt ichidagi barcha atribut va metodlarni ko‘rsatadi

```python
print(dir(t))
```

---

## 🔥 Amaliy misol (real case)

### JSON → Object

```python
data = {
    "ism": "Ali",
    "yosh": 20,
    "kurs": 3
}

class Talaba:
    pass

obj = Talaba()

for key, value in data.items():
    setattr(obj, key, value)

print(obj.__dict__)
```

---

## ⚖️ Oddiy usul vs Dinamik usul

### Oddiy:

```python
t.ism = "Ali"
```

### Dinamik:

```python
setattr(t, "ism", "Ali")
```

---

## 💡 Xulosa

Ushbu funksiyalar yordamida:

* Kod yanada moslashuvchan bo‘ladi
* Dinamik atributlar bilan ishlash osonlashadi
* API, ORM va serializerlarda keng qo‘llaniladi

---
