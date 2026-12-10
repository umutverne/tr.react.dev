---
title: preload
---

<Note>

[React tabanlı framework'ler](/learn/creating-a-react-app) kaynak yükleme işlemlerini çoğu zaman sizin yerinize yönetir, bu nedenle bu API'yi kendiniz çağırmanız gerekmeyebilir. Ayrıntılar için framework'ünüzün dokümantasyonuna bakın.

</Note>

<Intro>

`preload`, kullanmayı beklediğiniz stil dosyası, font veya harici script gibi bir kaynağı önceden indirmenizi sağlar.

```js
preload("https://example.com/font.woff2", {as: "font"});
```

</Intro>

<InlineToc />

---

## Başvuru dokümanı {/*reference*/}

### `preload(href, options)` {/*preload*/}

Bir kaynağı önceden yüklemek için `react-dom` içindeki `preload` fonksiyonunu çağırın.

```js
import { preload } from 'react-dom';

function AppRoot() {
  preload("https://example.com/font.woff2", {as: "font"});
  // ...
}

```

[Daha fazla örnek için aşağıya bakınız.](#usage)

`preload` fonksiyonu, tarayıcıya verilen kaynağı indirmeye başlaması gerektiğine dair bir ipucu verir. Bu da zaman kazandırabilir.

#### Parametreler {/*parameters*/}

* `href`: bir string. İndirmek istediğiniz kaynağın URL'si.
* `options`: bir nesne. Aşağıdaki özellikleri içerir:
  *  `as`: zorunlu bir string. Kaynağın türü. [Alabileceği değerler](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link#as) şunlardır: `audio`, `document`, `embed`, `fetch`, `font`, `image`, `object`, `script`, `style`, `track`, `video`, `worker`.
  *  `crossOrigin`: bir string. Kullanılacak [CORS politikası](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/crossorigin). Alabileceği değerler şunlardır: `anonymous` ve `use-credentials`. `as` değeri `"fetch"` olduğunda zorunludur.
  *  `referrerPolicy`: bir string. İndirme sırasında gönderilecek [Referrer header'ı](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link#referrerpolicy). Alabileceği değerler şunlardır: `no-referrer-when-downgrade` (varsayılan), `no-referrer`, `origin`, `origin-when-cross-origin` ve `unsafe-url`.
  *  `integrity`: bir string. Kaynağın [gerçekliğini doğrulamak](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) için kullanılan kriptografik hash.
  *  `type`: bir string. Kaynağın MIME türü.
  *  `nonce`: bir string. Katı bir Content Security Policy kullanırken [kaynağa izin vermek için](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/nonce) kullanılan kriptografik nonce.
  *  `fetchPriority`: bir string. Kaynağı indirmek için göreli bir öncelik önerir. Alabileceği değerler şunlardır: `auto` (varsayılan), `high` ve `low`.
  *  `imageSrcSet`: bir string. Yalnızca `as: "image"` ile kullanılır. [Görselin kaynak setini](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) belirtir.
  *  `imageSizes`: bir string. Yalnızca `as: "image"` ile kullanılır. [Görselin boyutlarını](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) belirtir.

#### Dönüş değeri {/*returns*/}

`preload` hiçbir şey döndürmez.

#### Uyarılar {/*caveats*/}

* `preload`'a yapılan birden çok eşdeğer çağrı, tek bir çağrıyla aynı etkiye sahiptir. `preload` çağrıları aşağıdaki kurallara göre eşdeğer kabul edilir:
  * İki çağrı aynı `href`'e sahipse eşdeğerdir, şu durum hariç:
  * `as` değeri `image` ise, iki çağrı aynı `href`, `imageSrcSet` ve `imageSizes` değerlerine sahip olduğunda eşdeğerdir.
* Tarayıcıda `preload`'u her durumda çağırabilirsiniz: bir bileşeni render ederken, bir Effect içinde, bir olay yöneticisinde ve benzeri yerlerde.
* Sunucu taraflı render sırasında veya Sunucu Bileşenleri render edilirken `preload` yalnızca bir bileşeni render ederken ya da bir bileşenin render edilmesinden kaynaklanan asenkron bir bağlamda çağırırsanız etki eder. Diğer tüm çağrılar yok sayılır.

---

## Kullanım {/*usage*/}

### Render sırasında önceden yükleme {/*preloading-when-rendering*/}

Bir bileşenin ya da alt elemanlarının belirli bir kaynağı kullanacağını biliyorsanız, o bileşeni render ederken `preload`'u çağırın.

<Recipes titleText="Önceden yükleme örnekleri">

#### Harici bir script'i önceden yükleme {/*preloading-an-external-script*/}

```js
import { preload } from 'react-dom';

function AppRoot() {
  preload("https://example.com/script.js", {as: "script"});
  return ...;
}
```

Tarayıcının script'i yalnızca indirmekle kalmayıp hemen çalıştırmaya başlamasını istiyorsanız, bunun yerine [`preinit`](/reference/react-dom/preinit) kullanın. Bir ESM modülü yüklemek istiyorsanız [`preloadModule`](/reference/react-dom/preloadModule) kullanın.

<Solution />

#### Bir stil dosyasını önceden yükleme {/*preloading-a-stylesheet*/}

```js
import { preload } from 'react-dom';

function AppRoot() {
  preload("https://example.com/style.css", {as: "style"});
  return ...;
}
```

Stil dosyasının belgeye hemen eklenmesini istiyorsanız (yani tarayıcının dosyayı yalnızca indirmekle kalmayıp hemen ayrıştırmaya başlamasını istiyorsanız), bunun yerine [`preinit`](/reference/react-dom/preinit) kullanın.

<Solution />

#### Bir fontu önceden yükleme {/*preloading-a-font*/}

```js
import { preload } from 'react-dom';

function AppRoot() {
  preload("https://example.com/style.css", {as: "style"});
  preload("https://example.com/font.woff2", {as: "font"});
  return ...;
}
```

Bir stil dosyasını önceden yüklüyorsanız, o stil dosyasının kullandığı fontları da önceden yüklemeniz akıllıca olur. Böylece tarayıcı, stil dosyasını indirip ayrıştırmayı bitirmeden fontu indirmeye başlayabilir.

<Solution />

#### Bir görseli önceden yükleme {/*preloading-an-image*/}

```js
import { preload } from 'react-dom';

function AppRoot() {
  preload("/banner.png", {
    as: "image",
    imageSrcSet: "/banner512.png 512w, /banner1024.png 1024w",
    imageSizes: "(max-width: 512px) 512px, 1024px",
  });
  return ...;
}
```

Bir görseli önceden yüklerken `imageSrcSet` ve `imageSizes` seçenekleri, tarayıcının [ekran boyutuna uygun boyuttaki görseli indirmesine](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) yardımcı olur.

<Solution />

</Recipes>

### Bir olay yöneticisinde önceden yükleme {/*preloading-in-an-event-handler*/}

Harici kaynaklara ihtiyaç duyulacak bir sayfaya veya state'e geçmeden önce, bir olay yöneticisinde `preload`'u çağırın. Böylece işlem, yeni sayfa veya state render edilirken çağırmanıza kıyasla daha erken başlar.

```js
import { preload } from 'react-dom';

function CallToAction() {
  const onClick = () => {
    preload("https://example.com/wizardStyles.css", {as: "style"});
    startWizard();
  }
  return (
    <button onClick={onClick}>Start Wizard</button>
  );
}
```
