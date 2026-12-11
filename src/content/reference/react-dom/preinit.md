---
title: preinit
---

<Note>

[React tabanlı framework'ler](/learn/creating-a-react-app) kaynak yükleme işlemlerini çoğu zaman sizin yerinize yönetir, bu nedenle bu API'yi kendiniz çağırmanız gerekmeyebilir. Ayrıntılar için framework'ünüzün dokümantasyonuna bakın.

</Note>

<Intro>

`preinit`, bir stil dosyasını veya harici bir script'i önceden indirip çalıştırmanızı sağlar.

```js
preinit("https://example.com/script.js", {as: "script"});
```

</Intro>

<InlineToc />

---

## Başvuru dokümanı {/*reference*/}

### `preinit(href, options)` {/*preinit*/}

Bir script'i veya stil dosyasını önceden başlatmak için `react-dom` içindeki `preinit` fonksiyonunu çağırın.

```js
import { preinit } from 'react-dom';

function AppRoot() {
  preinit("https://example.com/script.js", {as: "script"});
  // ...
}

```

[Daha fazla örnek için aşağıya bakınız.](#usage)

`preinit` fonksiyonu, tarayıcıya verilen kaynağı indirip çalıştırmaya başlaması gerektiğine dair bir ipucu verir. Bu da zaman kazandırabilir. `preinit` ile başlattığınız script'ler indirme tamamlandığında çalıştırılır. `preinit` ile başlattığınız stil dosyaları belgeye eklenir ve böylece hemen etkili olur.

#### Parametreler {/*parameters*/}

* `href`: bir string. İndirip çalıştırmak istediğiniz kaynağın URL'si.
* `options`: bir nesne. Aşağıdaki özellikleri içerir:
  *  `as`: zorunlu bir string. Kaynağın türü. Alabileceği değerler şunlardır: `script` ve `style`.
  * `precedence`: bir string. Stil dosyalarında zorunludur. Stil dosyasının diğerlerine göre nereye ekleneceğini belirtir. Önceliği yüksek olan stil dosyaları, önceliği düşük olanları geçersiz kılabilir. Alabileceği değerler şunlardır: `reset`, `low`, `medium` ve `high`.
  *  `crossOrigin`: bir string. Kullanılacak [CORS politikası](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/crossorigin). Alabileceği değerler şunlardır: `anonymous` ve `use-credentials`.
  *  `integrity`: bir string. Kaynağın [gerçekliğini doğrulamak](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) için kullanılan kriptografik hash.
  *  `nonce`: bir string. Katı bir Content Security Policy kullanırken [kaynağa izin vermek için](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/nonce) kullanılan kriptografik nonce.
  *  `fetchPriority`: bir string. Kaynağı indirmek için göreli bir öncelik önerir. Alabileceği değerler şunlardır: `auto` (varsayılan), `high` ve `low`.

#### Dönüş değeri {/*returns*/}

`preinit` hiçbir şey döndürmez.

#### Uyarılar {/*caveats*/}

* Aynı `href` ile `preinit`'e yapılan birden çok çağrı, tek bir çağrıyla aynı etkiye sahiptir.
* Tarayıcıda `preinit`'i her durumda çağırabilirsiniz: bir bileşeni render ederken, bir Effect içinde, bir olay yöneticisinde ve benzeri yerlerde.
* Sunucu taraflı render sırasında veya Sunucu Bileşenleri render edilirken `preinit` yalnızca bir bileşeni render ederken ya da bir bileşenin render edilmesinden kaynaklanan asenkron bir bağlamda çağırırsanız etki eder. Diğer tüm çağrılar yok sayılır.

---

## Kullanım {/*usage*/}

### Render sırasında önceden başlatma {/*preiniting-when-rendering*/}

Bir bileşenin ya da alt elemanlarının belirli bir kaynağı kullanacağını biliyorsanız ve kaynağın indirilir indirilmez çalıştırılıp hemen etkili olmasında sakınca yoksa, o bileşeni render ederken `preinit`'i çağırın.

<Recipes titleText="Önceden başlatma örnekleri">

#### Harici bir script'i önceden başlatma {/*preiniting-an-external-script*/}

```js
import { preinit } from 'react-dom';

function AppRoot() {
  preinit("https://example.com/script.js", {as: "script"});
  return ...;
}
```

Tarayıcının script'i indirmesini ama hemen çalıştırmamasını istiyorsanız, bunun yerine [`preload`](/reference/react-dom/preload) kullanın. Bir ESM modülü yüklemek istiyorsanız [`preinitModule`](/reference/react-dom/preinitModule) kullanın.

<Solution />

#### Bir stil dosyasını önceden başlatma {/*preiniting-a-stylesheet*/}

```js
import { preinit } from 'react-dom';

function AppRoot() {
  preinit("https://example.com/style.css", {as: "style", precedence: "medium"});
  return ...;
}
```

Zorunlu olan `precedence` seçeneği, stil dosyalarının belge içindeki sırasını kontrol etmenizi sağlar. Önceliği yüksek olan stil dosyaları, önceliği düşük olanları geçersiz kılabilir.

Stil dosyasını indirmek ama belgeye hemen eklememek istiyorsanız, bunun yerine [`preload`](/reference/react-dom/preload) kullanın.

<Solution />

</Recipes>

### Bir olay yöneticisinde önceden başlatma {/*preiniting-in-an-event-handler*/}

Harici kaynaklara ihtiyaç duyulacak bir sayfaya veya state'e geçmeden önce, bir olay yöneticisinde `preinit`'i çağırın. Böylece işlem, yeni sayfa veya state render edilirken çağırmanıza kıyasla daha erken başlar.

```js
import { preinit } from 'react-dom';

function CallToAction() {
  const onClick = () => {
    preinit("https://example.com/wizardStyles.css", {as: "style"});
    startWizard();
  }
  return (
    <button onClick={onClick}>Start Wizard</button>
  );
}
```
