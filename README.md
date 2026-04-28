# JMETER Results
## GUI
/all-student JMETER test results: ![all-student.png](jmeter_results/gui/all-student.png)
/all-student-name JMETER test results: ![all-student-name.png](jmeter_results/gui/all-student-name.png)
/highest-gpa JMETER test results: ![highest_gpa.png](jmeter_results/gui/highest-gpa.png)
## CMD
/all-student JMETER test results: ![all-student.png](jmeter_results/cmd/all-student.png)
/all-student-name JMETER test results: ![all-student-name.png](jmeter_results/cmd/all-student-name.png)
/highest-gpa JMETER test results: ![highest_gpa.png](jmeter_results/cmd/highest-gpa.png)

# Kesimpulan Setelah Optimizing
Setelah dilakukan proses profiling dan optimasi performa, pengujian ulang menggunakan Apache JMeter menunjukkan adanya peningkatan performa yang signifikan dibandingkan pengukuran awal. Waktu respons pada seluruh endpoint menjadi lebih cepat, dan sistem mampu menangani beban dengan lebih stabil. Hasil ini juga konsisten dengan analisis saat profiling, di mana bagian-bagian yang sebelumnya memperlambat proses telah berhasil diperbaiki. Secara keseluruhan, optimasi yang dilakukan sangat efektif dalam meningkatkan kinerja aplikasi, baik dari sisi waktu proses maupun efisiensi penggunaan sumber daya.

### Results:
/all-student JMETER test results: ![all-student.png](jmeter_results/after_optimize/all-student.png)
/all-student-name JMETER test results: ![all-student-name.png](jmeter_results/after_optimize/all-student-name.png)
/highest-gpa JMETER test results: ![highest_gpa.png](jmeter_results/after_optimize/highest-gpa.png)

# Reflection
1. Performance testing menggunakan Apache JMeter berfokus pada pengukuran kinerja aplikasi dari sisi eksternal seperti response time, throughput, dan stabilitas di bawah beban tertentu, sedangkan profiling dengan IntelliJ Profiler berfokus pada analisis internal kode seperti penggunaan CPU, memori, serta eksekusi method untuk menemukan bagian yang tidak efisien.
2. Profiling membantu mengidentifikasi titik lemah dengan menunjukkan bagian kode yang paling sering dipanggil atau paling banyak memakan waktu, sehingga lebih mudah memahami sumber masalah secara spesifik.
3. IntelliJ Profiler cukup efektif dalam membantu analisis bottleneck karena memberikan visualisasi yang jelas terhadap performa method dan penggunaan resource, sehingga mempermudah saya dalam menentukan bagian kode yang perlu dioptimalkan tanpa harus menebak-nebak.
4. Tantangan utama meliputi kesulitan dalam membaca hasil profiling dan membedakan bottleneck yang signifikan dengan yang tidak, yang dapat diatasi dengan melakukan pengujian berulang dan memfokuskan analisis pada bagian yang paling berdampak, serta hanya melihat informasi yang paling penting saat ini pada hasil profiling pada satu waktu.
5. Manfaat utama penggunaan IntelliJ Profiler adalah kemampuan untuk melihat detail performa aplikasi secara mendalam, mengidentifikasi inefisiensi kode, serta membantu pengambilan keputusan optimasi yang lebih tepat.
6. Jika hasil profiling dan JMeter tidak sepenuhnya sama, dilakukan pengecekan ulang dengan berbagai kondisi dan melihat pola yang konsisten, lalu memprioritaskan perbaikan pada bagian yang terbukti berdampak pada performa secara nyata.
7. Strategi optimasi dilakukan dengan memperbaiki cara akses data, menyederhanakan logika yang tidak efisien, dan mengurangi operasi yang tidak perlu, kemudian memastikan tidak mengganggu fungsionalitas dengan melakukan pengujian ulang dan membandingkan hasil sebelum dan sesudah perubahan.
