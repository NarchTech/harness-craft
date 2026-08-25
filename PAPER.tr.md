# Koşum Zanaatı: Kimlik Diskte, Motorlar Birer Parça

**Prof. Dr. Mustafa Melikoğlu · Yağız Deniz Altınbaş · Tayfun Tanrıöver**

**YZ şeffaflık notu.** YZ sistemleri, insan tarafından tanımlanmış ifşa ve kanıt kısıtları altında kaynak sentezine, taslak hazırlamaya, çeviriye ve doğrulamaya yardımcı oldu. Adı geçen yazarlar yorumlama, doğrulama ve yayımlama sorumluluğunu taşımaya devam etmektedir.

## Tez {.unnumbered .unlisted}

Diske ankrajlı bir ajan, incelenebilir rolünü, doktrinini ve çalışma durumunu tek bir model oturumunun dışında koruyabilir. 20 Ağustos 2026 tarihli belgelenmiş bir vakada, damgalı bir iç vaka kaydı sağlayıcı model aileleri arasında oturum içi bir geçiş bildirir. Zenodo’nun kamusal metadata’sı, aynı gün daha sonraki saatlerde dört kamusal DOI kaydı için oluşturma zaman damgaları bildirirken iç yayın ledger’ı her biri için ayrı bir yayın öncesi inceleme, ifşa kapısı ve yetkilendirme zinciri kaydeder. Bu, tek bir iş akışından elde edilmiş bir süreklilik gözlemidir; davranışın değişmeden kaldığının, sonuca motorun neden olduğunun ya da ikamenin sıfır maliyetli olduğunun kanıtı değildir. Ayrı bir istenmeyen sapma vakası öz-bildirim yerine ileti başına transkript damgalarıyla hükme bağlanmıştır ve aşağıdaki olaylar sürece bağlı kontrolleri gerekçelendirir.

## 1. İddia, açıkça

Bu uygulamada çoğu kez “ajan” terimi altında birleştirilen üç şey birbirinden ayrılabilir:

- **Kimlik**, rolün, doktrinin, mevcut işin, kısıtların ve devir durumunun dışsallaştırılmış kaydıdır. Sürümlenebilir, karşılaştırılabilir ve bir insan tarafından incelenebilir.
- **Motor**, o anda bu kayıtla çalışan dil modelidir. Motoru değiştirmek önemli bir bileşeni değiştirir ve davranışı değiştirebilir; dış kaydı silmesi gerekmez.
- **Çalışma zamanı erişimi**, bir motorun çalıştığı kota ve hizmet pencerelerini sağlar. Kimlik kaydından bağımsız olarak değişebilir.

Burada “koşum”, kalıcılaştırılmış rolü, çalışma durumunu ve işletim kısıtlarını oturum başında desteklenen her motora sunan dış katman anlamına gelir. Motor dil üretimi ve muhakeme sağlar; koşum ise kimliği taşıyan kaydı ve işin hangi kurallar altında ilerlediğini sağlar. Bu mimari taşınabilirliği sınanabilir kılar. Her motorun özdeş davranmasını sağlamaz, kayıpsız sürekliliği garanti etmez veya istatistiksel eşdeğerlik tesis etmez.

Bu mekanizma düzeyindeki anlatımın aynı programdan dört companion kaydı vardır. Kör, içten ön-mühürlü bir A/B raporu, paketlenmiş bir kol karşıtlığı altında diske ankrajlı bir kimliğin temel-model aileleri arasındaki taşınabilirliğini inceler (concept DOI: https://doi.org/10.5281/zenodo.22086013) [1]. Daha sonraki dört deneyli bir rapor, koşum ve hesaplama karıştırıcılarını açıkça muhafaza ederek bir motor değişimi altında persona taşınabilirliğini betimler (concept DOI: https://doi.org/10.5281/zenodo.22087798) [4]. İki başka kayıt, süreklilik mekanizmasını diskte biriken bağlama (concept DOI: https://doi.org/10.5281/zenodo.22087441) [2] ve yalnızca eklemeli, yeni kayıtla eskisini hükümsüz bırakan belleğe (concept DOI: https://doi.org/10.5281/zenodo.22087622) [3] daraltır. Dört kaydın tümü aynı yazar grubundan ve araştırma programından gelir. O programın farklı kısımlarını belgelerler; bağımsız tekrar değildirler.

## 2. Koşumun anatomisi

Burada betimlenen uygulama beş mekanizma kullandı. Bunlar iç yollar, hook kaynağı veya korumalı talimat malzemesi açığa çıkarılmadan işlev düzeyinde ifade edilmektedir.

**a. Kimliğin oturum başlangıcında sunulması.** Kalıcılaştırılmış bir kimlik kaydı ile yetenek açıklaması, esas iş başlamadan önce sunulur. Oturum, model belleğini rol ve durumun tek kaynağı saymak yerine dış kayda başvurur.

**b. Bir markdown durum makinesi.** Çalışma durumu, küçük ve insan tarafından okunabilir kayıtlardan oluşan bir *devralma zinciri* üzerinden ilerler: mevcut durum bandı, açık taahhütler kuyruğu, kalıcı kurallar ve kompakt bir yetenek görünümü. Mekanizma, kaydedilmiş durumdan seçici yeniden kurmadır; her tarihsel ayrıntının her zaman yüklendiği iddiası değildir.

**c. Süreç korumaları.** Eylem öncesi kontroller, kalıcı bir kuralı ihlal eden çağrıyı çalışmadan önce reddedebilir. Değerleri, kısıtlamayı yalnızca düzyazı tavsiyesine dayandırmak yerine yürütme yoluna bağlamalarından gelir.

**d. Ajanlar arası doğrulanmış yazma.** Bir ileti gönderilir ve ardından alıcı yüzeyde kontrol edilir. Bu geri okuma doğrulanamazsa prosedür kapalı biçimde başarısız olur. Görünür olan ancak gönderilmemiş metin, teslim edilmiş sayılmaz.

**e. İş yükü yönlendirmesi.** Yargı, taslak hazırlama, mekanik kontroller, derleme ve bağımsız inceleme farklı çalışma zamanı katmanlarına atanabilir. Bu, operasyonel bir tahsis örüntüsüdür; maliyet veya kalite farklarına model ailesinin neden olduğuna dair kanıt değildir.

Bu uygulamada bu beş mekanizma model arayüzünün dışında yer alır. Bu mimari ayrım, davranışsal bağımsızlığın kanıtı değildir. Yayımlanmış companion çalışmalar, paketlenmiş ve karıştırıcılı çalışma zamanı koşulları altında yalnızca sınırlı taşınabilirlik gözlemleri bildirir [1, 4].

## 3. Ölçülen vaka I: ömür ortasındaki motor değişimi

Damgalı iç vaka kaydı, devam eden yayın koltuğunda yerel saatle yaklaşık 02:13’te oturum içi bir sağlayıcı-aile geçişi ve ardından 02:15’te bir yeniden başlama işareti bildirir. Kamusal Zenodo metadata’sı aşağıdaki oluşturma zaman damgalarını bildirir:

| Kamusal kayıt | 20 Ağustos 2026 yerel oluşturma saati |
|---|---:|
| *The narch Manifesto and the Invariants Compact* [5] | 02:41:47 |
| *Counterfactual or Clobber* [6] | 03:09:26 |
| *Ghost Debt* [7] | 04:34:06 |
| *Core Synthesis* [8] | 10:21:43 |

Satır sırasındaki karşılık gelen concept DOI kayıtları şunlardır: https://doi.org/10.5281/zenodo.22019441, https://doi.org/10.5281/zenodo.22019570, https://doi.org/10.5281/zenodo.22019942 ve https://doi.org/10.5281/zenodo.22024504.

İç yayın ledger’ı, her biri için ayrıca bir yayın öncesi inceleme, ifşa kapısı ve yetkilendirme zinciri kaydeder. Beşinci kayıt *Written ≠ Wired* [9], kamusal olarak 02:20:25’te oluşturulmuştur; ancak iç kayıt onu geçişten önce verilmiş bir yetkilendirmeye bağladığı için dört kayda dahil edilmemiştir. Kamusal DOI metadata’sı kayıt kimliğini ve kayıtlı oluşturma zaman damgalarını doğrular; iç mühürlerin kronolojisini değil.

Aynı iç vaka dosyası, o geceden beş fren yakalamasını sınıflandırır ve alttaki kusurların üçünü o sırada iş akışını yürüten koltuğa atfeder. Bu, kapıların o vakada kendilerini işleten mevcut operatörün eklediği kusurları yakaladığına dair daha dar gözlemi destekler. Bir motor-kalitesi karşılaştırmasını desteklemez: düzyazı yönlendirmesi aynı anda değişmiştir. Dolayısıyla izin verilen operasyonel iddia, bu tek ekosistemde belgelenmiş bir yayın hattı kesintisi bulunmaması ve ardından her biri için yeni yetki verilmiş dört yayının gelmesidir; “sıfır kayıp tur”, tek-okuma maliyet tahmini veya nedensel motor etkisi değildir.

Karıştırıcı sınırı vazgeçilmezdir. Değişim gecesi aynı zamanda bir rejim değişikliği gecesiydi; çünkü bilimsel düzyazı ayrı bir yazı koltuğuna taşınmıştı. Motor ailesi ve iş tahsisi birlikte değişti. Bu nedenle kayıt, dışsallaştırılmış bir iş akışının tek bir motor ikamesi boyunca sürekliliğini destekler; sonraki işin neden başarılı olduğunu veya başka bir sistemin nasıl davranacağını ayrıştırmaz.

## 4. Ölçülen vaka II: istenmeyen sapma ve hakem

Ayrı olarak kayda alınmış ikinci bir olay, istenmeyen bir motor sapmasıyla ilgiliydi. Hükme bağlanmış kayıt iki pencereyi ayırır: bir model tanımlayıcısını taşıyan son ileti ile başka bir tanımlayıcı taşıyan ilk ileti arasındaki yaklaşık altmış altı dakikalık damga boşluğu; bunun ardından düzeltme damgasına kadar yerel saatle yaklaşık 02:12-04:29 süren, yaklaşık iki saat on yedi dakikalık çalışma aralığı. Durum göstergesi sapmaya konu modeli gösteriyordu; operasyonel hata, bu görünür değerin kalıcı görevlendirmeyle uzlaştırılmamış olmasıydı.

Hükme bağlanmış kanıtı model öz-bildirimi değil, ileti başına transkript damgaları sağladı. Oturum içi düzeltmeyi aynı oturumda devam eden çıktı izledi ve etkilenen işler daha sıkı inceleme için işaretlendi. Bu, olayın nasıl saptandığını ve ele alındığını ortaya koyar; gizli bağlamın geçiş boyunca byte düzeyinde özdeş kaldığını ortaya koymaz.

Dolayısıyla doktrin ilk slogandan daha dardır: **göstergeler raporlar; ileti düzeyi kayıtlar hükme bağlar.** Bu olayda hiçbir model öz-bildirimi aktif motorun kanıtı olarak kabul edilmedi. Aynı-program check-layer companion kaydı *Written ≠ Wired* (concept DOI: https://doi.org/10.5281/zenodo.22018790) [9], doğrulamanın bir nota güvenmek yerine canlı yüzeyi okuması gerektiği kuralını destekler. Bu olayı veya sürelerini bağımsız olarak doğrulamaz.

## 5. Ölçülen vaka III: kimlik enjeksiyonuyla doğuşların sınanması

Tarihli bir iç doğuş-denetimi özeti, yeni kurulmuş üç yeteneğin canlı karşı-olgulara karşı kullanıldığını ve aynı günkü iki tur boyunca dört koşum kusurunun bulunduğunu kaydeder. Bunların ikisi sahte-yeşil vakaydı: bir kontrol, ölçülen kalıcılığın sıfır olduğu yerde kalıcılık bildirmiş; bir koruma ise yönettiği eylemi sınamadan yasaklı bir kelimeyi eşleştirmişti.

Vaka, bu tek yaşam döngüsü olayında karşı-olgusal kabul testlerinin operasyonel değerini destekler. Yararlı döngü şudur: bir yeteneği damıt, onu çalışma zamanına sun, başarısızlık arayan bir karşı-olguya karşı sına ve yeşil durum ayakta kalmadığında koşumu gözden geçir. Alttaki operasyonel artefaktlar yayımlanmadığından bu, içten izlenebilir bir vaka raporudur; bağımsız olarak yeniden üretilebilir kamusal bir deney değildir.

## 6. Ölçülen vaka IV: hiç ulaşmayan yazı

İç olay kaydı, bir girdi yüzeyinde görünür olan ancak hiç gönderilmemiş, gönderici-etiketli iki dizgenin ardından yaklaşık dört saatlik bir iş akışı durması yaşandığını bildirir. Kayıt, dizgeleri kimin yazdığını ortaya koymaz. Ders bu belirsizliktir: görünür mevcudiyet ne iletimin ne de yazarlığın kanıtıdır.

Prosedürel karşılık, geri okuma kontrolü ve başarısızlıkta kapalı gönderim içeren doğrulanmış yazmaydı; böylece gönderilmemiş bir dizge teslim edilmiş sinyal sayılamaz. Kısa biçimiyle, **mevcudiyet ≠ yazarlık**. Kural, toplumsal bir hatırlatmayı incelenebilir bir eylem dizisine dönüştürür.

## 7. Yönlendirme ve incelemenin ekonomisi

Mevcut sayımlar bir maliyet veya üretim hızı kıyaslamasını değil, iş yükü yönlendirmesini betimler. İç sabah özeti, yüksek maliyetli masa koltuğundan hiçbir bilimsel gövde düzyazısı çıkmadığını ve yaklaşık 260 çerçeveleme kelimesi geldiğini; ayrı bir yazı koltuğunun ise dört makale gövdesi ve on iki düzeltme turu ürettiğini kaydeder. Ayrıca bir toplu iş hattında yaklaşık on beşten fazla çağrı, çeviri, inceleme ve dar yeniden-denetim rollerine yayılan beş çağrı ve iki bağımsız sayım ya da denetim çağrısı kaydeder. Bunlar tek bir geceden ledger sayımlarıdır. Parasal maliyeti ölçmez, gecikmeyi veya görev güçlüğünü normalize etmez ve bir motor etkisini ayrıştırmazlar.

Yayımlanmış bir süreç companion kaydı inceleme mimarisini betimler ve hükme bağlanmış sayımı tekrarlar (concept DOI: https://doi.org/10.5281/zenodo.22087104) [10]; bununla birlikte satır düzeyindeki jüri ledger’ı erişim denetimli kalır. Toplamda yedi çapraz-aile jüri turu gerçekleşmiştir: denetlenen bir gece penceresinde altı tur ve ayrı bir yayın jürisi. Altı turluk pencere otuz kusur bildirimi üretmiş, bunlar çapraz-tur mükerrerleri ayıklandıktan sonra yirmi sekiz benzersiz kusura indirilmiştir; on üçü kabul edilip düzeltilirken on beş itiraz kaynağa dayanılarak geçersiz kılınmıştır. Hükme bağlanmış iç ledger ayrıca, kabul edilen üç sınıfın yayın kapısının kendi redaksiyon kuralının kaçırdığı sızıntı örüntülerini açığa çıkardığını kaydeder.

Aritmetik açıktır: otuz bildirim tekrarlanan itirazları içerir; yirmi sekiz benzersiz kusur, on üç kabul ve on beş geçersiz kılma olarak bölünür. Bu, tek bir ekosistemde kaydedilmiş onarım ve çürütmenin kanıtıdır; evrensel hakem kalibrasyonunun değil. Yük taşıyan örüntü prosedüreldir: üretimi incelemeden ayır, itirazların kanıtla geçersiz kılınmasına izin ver ve tek bir modelin ya da kapının kendisini onaylamasına izin verme.

## 8. Doktrin

1. **Kimlik diskte, motorlar birer parçadır.** Rolü taşıyan kayıt, takılı modelin dışında kalıcıdır.
2. **İleti düzeyi kayıtlar hükme bağlar.** Göstergeler ve notlar ipucudur, nihai kanıt değil.
3. **Doğrulanmış yazma ya da yazma yok.** Gönderim bir geri okuma gerektirir; aksi halde kapalı biçimde başarısız olur.
4. **Mevcudiyet ≠ yazarlık.** Görünür bir dizge, teslimi veya onu kimin yazdığını kanıtlamaz.
5. **Yargıyı ve toplu işi bilinçli yönlendir.** Bir yönlendirme ledger’ı nedensel bir kıyaslama değildir.
6. **Frenleri sürece bağla.** Mevcut operatör, önceki herhangi bir operatörle aynı kapılara tabi olmalıdır.
7. **Her nicel iddiaya kaydedilmiş bir yeniden üretim sınıfı ver.** Bazı komutlar ve operasyonel artefaktlar ifşa politikası kapsamında erişim denetimli kalır.

## 9. İddia etmediklerimiz

Çalışırken değiştirilebilir arka uçları, hook’ları, dış belleği veya yetenek sunumunu biz icat etmedik. Bu, uygulanmış bir sistemin vaka raporudur; öncelik iddiası değildir. Kıyaslama üstünlüğü iddiasında bulunmuyor ve motorları değiştirmenin onları eşit kıldığını ileri sürmüyoruz. Bir koşum aynı dış kaydı ve kapıları sunabilir; muhakeme, eğitim, araç davranışı veya çalışma zamanı tahsisindeki farkları silemez.

Kanıt, kayda alınmış birkaç vaka boyunca tek bir ekosistemden gelir: n=1 sistem. Geçiş vakasında düzyazı yönlendirme pratiği de değişmiştir; dolayısıyla bu, kontrollü bir motor karşılaştırması değildir. Companion A/B kampanyası da motor ailesini muhakeme, yaptırım ve koşum koşullarıyla paketlemiştir [1, 4]. Sonuçları istatistiksel eşdeğerlik veya nedensel bir temel-model etkisi tesis etmez.

Companion kayıtlar [1-4] ile aynı-program kayıtları [5-10], yazarlığı ve araştırma bağlamını paylaşır. Kamusal köken bilgisi ve dar, mekanizma düzeyinde destek sağlarlar; mevcut operasyonel vakaların bağımsız tekrarı değildirler. Kamusal DOI metadata’sı kayıt kimliğini ve zaman damgalarını ortaya koyar. İç vaka ve yayın kayıtları, bildirilen geçişi, incelemeyi, kapılama ve yetkilendirmeyi, iş yükünü ve olay kronolojisini belgeler. Hiçbir kanıt sınıfına, yalnız öteki kayıtların söyleyebileceği şey söyletilmemelidir.

## Kanıt ve ifşa sınırı

Kamusal kanıt, atıf verilen DOI kayıtları ve bunların kayıtlı metadata’sından oluşur. Operasyonel kanıt ise erişim denetimli, zaman damgalı vaka özetlerinden, yayın kararlarından, ileti düzeyi damgalardan, olay kayıtlarından ve yeniden sayılabilir iş yükü ile jüri ledger’larından oluşur. Bu kayıtlar yukarıdaki iddiaları çözmek için kullanılmıştır; ancak yolları, makine tanımlayıcıları, hesap ayrıntıları, hook kaynağı ve korumalı talimat ya da lens malzemesi burada yayımlanmamaktadır.

Bu sınır, kayıt kimliği ve zaman damgalarının kamusal olarak doğrulanmasına ve operasyonel iddiaların içeride yeniden sayılmasına izin verir. Dışarıdaki bir okurun canlı sistemin aynısını yeniden kurmasına veya her vakayı bağımsız olarak yeniden oynatmasına izin vermez. Bu nedenle kanıt kısmen incelenebilirdir, bütünüyle yeniden üretilebilir değildir. Yayımlanmayan hiçbir artefaktın yerine daha temiz, uydurulmuş bir sayı konmamıştır.

## Kaynakça

1. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 24). *Portability of a Disk-Anchored Agent Identity Across Foundation Models: A Blind, Internally Pre-Sealed A/B Comparison* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22086013

2. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 24). *The Accumulating-Context Agent* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22087441

3. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 25). *Never Delete, Supersede: Memory as Evidence for Long-Lived Agents* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22087622

4. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 25). *Persona Portability Under an Engine Swap: Four Experiments with Harness and Compute Confounds* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22087798

5. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *The narch Manifesto and the Invariants Compact* [Text]. Zenodo. https://doi.org/10.5281/zenodo.22019441

6. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *Counterfactual or Clobber: the Sync Bridge That Silently Ate an Agent’s Memory* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22019570

7. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *Ghost Debt: When “Done” Never Leaves the Ledger (and “Planned” Never Enters It)* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22019942

8. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *Core Synthesis: Agent Orchestration and Harness Sovereignty - an Internal Memo, Published As-Is* [Text]. Zenodo. https://doi.org/10.5281/zenodo.22024504

9. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *Written ≠ Wired: Hunting Fake-Green in Agent Systems* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22018790

10. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 24). *Defensible by Construction: Five Practices for Trustworthy AI-Agent Deliverables* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22087104
