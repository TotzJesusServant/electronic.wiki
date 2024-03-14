Welcome to the electronic wiki!


Untuk catu daya AC, tegangan dan arus pada kapasitor akan mengalami perubahan secara periodik. Dalam kasus ini, tegangan pada kapasitor akan mengikuti bentuk gelombang sinusoidal. Arus pada kapasitor akan selalu berselisih fase \( \frac{\pi}{2} \) atau \( 90^\circ \) terhadap tegangan pada kapasitor.

Kita dapat menggunakan hukum dasar untuk kapasitor pada rangkaian AC, yang menyatakan bahwa arus pada kapasitor \( I_C \) terkait dengan turunan tegangan \( V_C \) terhadap waktu \( t \), dinyatakan sebagai:

\[ I_C(t) = C \frac{dV_C(t)}{dt} \]

Dalam kasus tegangan sinusoidal \( V_C(t) = V_m \sin(\omega t) \), turunan terhadap waktu \( \frac{dV_C(t)}{dt} \) adalah \( \omega V_m \cos(\omega t) \), di mana \( \omega = 2\pi f \) adalah frekuensi angular, \( f \) adalah frekuensi gelombang sinusoidal, dan \( V_m \) adalah amplitudo tegangan sinusoidal.

Berikut ini contoh kode Python untuk membuat grafik tegangan dan arus pada kapasitor terhadap waktu dalam sinyal AC sinusoidal:

```python
import numpy as np
import matplotlib.pyplot as plt

# Parameter
Vm = 10  # Amplitudo tegangan (Volt)
f = 50  # Frekuensi gelombang sinusoidal (Hz)
R = 1000  # Resistansi (Ohm)
C = 1e-6  # Kapasitansi (Farad)

# Frekuensi angular
omega = 2 * np.pi * f

# Rentang waktu
t = np.linspace(0, 0.02, 1000)  # Waktu (detik)

# Tegangan pada kapasitor (gelombang sinusoidal)
Vc = Vm * np.sin(omega * t)

# Arus pada kapasitor
Ic = C * omega * Vm * np.cos(omega * t)

# Plot grafik
plt.figure(figsize=(10, 6))

plt.subplot(2, 1, 1)
plt.plot(t, Vc, 'b')
plt.title('Tegangan pada Kapasitor terhadap Waktu')
plt.xlabel('Waktu (s)')
plt.ylabel('Tegangan pada Kapasitor (V)')
plt.grid(True)

plt.subplot(2, 1, 2)
plt.plot(t, Ic, 'r')
plt.title('Arus pada Kapasitor terhadap Waktu')
plt.xlabel('Waktu (s)')
plt.ylabel('Arus pada Kapasitor (A)')
plt.grid(True)

plt.tight_layout()
plt.show()
```

Dalam contoh ini, kita mengasumsikan tegangan gelombang sinusoidal dengan amplitudo \( V_m = 10 \) Volt dan frekuensi \( f = 50 \) Hz. Kamu bisa mengubah nilai-nilai ini sesuai kebutuhan.