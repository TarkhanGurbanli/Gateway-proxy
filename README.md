# Gateway-proxy

## 🔁 Proxy Türleri ve Açıklamaları

| Tür                                    | Açıklama                                                                                        | Kullanım Alanı                                                         |
| -------------------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Forward Proxy**                      | İstemci tarafında yer alır. İstemcinin isteğini hedef sunucuya yönlendirir.                     | Şirket ağlarında, okul internetlerinde erişim kontrolü veya IP gizleme |
| **Reverse Proxy**                      | Sunucu tarafında yer alır. İstemciden gelen istekleri alır, uygun arka uç sunucuya yönlendirir. | Load balancing, API Gateway, güvenlik duvarı, caching                  |
| **Transparent Proxy**                  | İstemciden veya sunucudan gizlenmiş şekilde çalışır. Genelde kullanıcı fark etmez.              | İçerik filtreleme, trafiği izleme (örneğin ağ güvenliği)               |
| **Open Proxy**                         | Herkese açık proxy’dir. Herkes kullanabilir.                                                    | Genelde tavsiye edilmez, çünkü güvenlik riski taşır.                   |
| **Anonymous Proxy**                    | İstemci IP'sini gizler. Hedef sunucu istemciyi tanıyamaz.                                       | Kimlik gizleme, IP takibi engelleme                                    |
| **High Anonymity Proxy (Elite Proxy)** | IP'yi gizler ve proxy kullanıldığını bile hissettirmez.                                         | Daha yüksek gizlilik gereken durumlar                                  |
| **Load Balancer Proxy**                | Reverse proxy’dir ama özel olarak yük dengeleme yapar.                                          | Trafiği çok olan sistemlerde yükü dağıtmak için                        |
