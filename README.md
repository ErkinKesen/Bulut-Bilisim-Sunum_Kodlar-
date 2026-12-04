//ders

{
  "varsayilan": "https://en.wikipedia.org/wiki/Bal%C4%B1kesir",
  "ulkeler": {
    "TR": "https://tr.wikipedia.org/wiki/Bal%C4%B1kesir",
    "FR": "https://fr.wikipedia.org/wiki/Bal%C4%B1kesir"
  }
}


//amazon

{
  "varsayilan": "https://www.amazon.com.",
  "ulkeler": {
    "TR": "https://www.amazon.com.tr",
    "FR": "https://www.amazon.fr"
  }
}



export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const slug = url.pathname.slice(1);                 
    const ulke = request.cf?.country ?? "XX";            
    if (!slug) {
      return new Response(
        'Merhaba! Cloudflare Edge sunucusundan baglaniyorsunuz.\nTespit Edilen Ulkeniz: ${ulke}\nKullanim: ${url.origin}/comu`,
        { headers: { "content-type": "text/plain; charset=utf-8" } }
      );
    }

   const kayit = await env.LINKS.get(slug, "json");     // KV'den oku
    if (!kayit) return new Response("Baglanti bulunamadi", { status: 404 });

   const hedef = kayit.ulkeler?.[ulke] ?? kayit.varsayilan;

   return new Response(null, {
      status: 302,
      headers: {
        "Location": hedef,
        "Cache-Control": "no-store",
        "X-Ulke": ulke,
        "X-Uc-Noktasi": request.cf?.colo ?? "yerel",
      },
    });
  },
};


