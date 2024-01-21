def tukar_data(arr, i, j): """ Fungsi ini bertugas menukar nilai antara dua elemen di dalam array arr pada posisi i dan j.

Parameters:
    - arr: Array yang berisi elemen-elemen yang akan ditukar.
    - i, j: Indeks elemen yang akan ditukar.
"""
arr[i], arr[j] = arr[j], arr[i]