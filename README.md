import React, { useEffect, useMemo, useState } from "react";

/**
 * MVP E‑commerce de Calçados — Demo React (PLP → PDP → Carrinho → Checkout)
 * - Foco em calçados, com filtros por tamanho/cor, guia de medidas por marca,
 *   PDP completa (título, preço, variações, política de trocas), carrinho lateral e banner LGPD.
 * - Tudo em um único arquivo para facilitar demonstração e iteração.
 * - Usa Tailwind CSS (já disponível no Canvas) e componentes HTML sem dependências externas.
 */

// ---------- Utilidades ----------
const sizesBR = ["33","34","35","36","37","38","39","40","41","42","43","44"];

function currency(n:number){
  return n.toLocaleString("pt-BR",{ style:"currency", currency:"BRL"});
}

function formatCEP(v:string){
  const only = v.replace(/\D/g, "");
  if(only.length <=5) return only;
  return `${only.slice(0,5)}-${only.slice(5,8)}`.slice(0,9);
}

function parcelamento(valor:number, parcelas=10){
  return `${parcelas}x de ${currency(valor/parcelas)} sem juros`;
}

// Guia de medidas por marca (simplificado para demo)
const sizeGuide: Record<string,{BR:string; US:string; EU:string; CM:string}[]> = {
  "Ramarim": sizesBR.map((br,i)=>({BR:br, US:(5+i*0.5).toFixed(1), EU:String(34+i), CM:(21.5+i*0.5).toFixed(1)})),
  "Pegada": sizesBR.map((br,i)=>({BR:br, US:(5+i*0.5).toFixed(1), EU:String(34+i), CM:(22.0+i*0.5).toFixed(1)})),
  "Olympikus": sizesBR.map((br,i)=>({BR:br, US:(5+i*0.5).toFixed(1), EU:String(34+i), CM:(22.0+i*0.5).toFixed(1)})),
};

// ---------- Dados de produto (mock) ----------
export type Product = {
  id: string;
  name: string;
  brand: "Ramarim"|"Pegada"|"Olympikus"|"Ferracini";
  type: "Tênis"|"Bota"|"Sapatênis"|"Chinelo"|"Sandália";
  gender: "Masculino"|"Feminino"|"Infantil";
  colors: {name:string; hex:string}[];
  images: {src:string; alt:string}[];
  price: number;
  oldPrice?: number;
  rating: number; // 0-5
  sku: string;
  materials: string;
  heel?: string;
  weight?: string;
  sizes: {br:string; stock:boolean}[];
  highlights?: string[];
  description: string;
};

const PRODUCTS: Product[] = [
  {
    id:"ram-2483232-branco",
    name:"Tênis Casual Ramarim 2483232 Branco",
    brand:"Ramarim",
    type:"Tênis",
    gender:"Feminino",
    colors:[{name:"Branco", hex:"#f4f4f5"},{name:"Preto", hex:"#0a0a0a"}],
    images:[
      {src:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?q=80&w=1200&auto=format&fit=crop", alt:"Tênis branco Ramarim em fundo claro"},
      {src:"https://images.unsplash.com/photo-1543508282-6319a3e2621f?q=80&w=1200&auto=format&fit=crop", alt:"Detalhe lateral do tênis"},
    ],
    price: 199.90,
    oldPrice: 259.90,
    rating: 4.7,
    sku:"2483232-BRANCO",
    materials:"Napa Plus com mesh; solado em borracha",
    heel:"3 cm",
    weight:"~280 g",
    sizes: sizesBR.map((s)=>({br:s, stock:!(["33","34","44"].includes(s))})),
    highlights:["Palmilha macia","Solado com ótima aderência","Design urbano"],
    description:"Modelo casual com conforto e leveza para o dia a dia. Recomenda-se consultar a tabela de medidas da marca antes de comprar.",
  },
  {
    id:"peg-172105-preto",
    name:"Sapatênis Pegada 172105 Preto Couro",
    brand:"Pegada",
    type:"Sapatênis",
    gender:"Masculino",
    colors:[{name:"Preto", hex:"#111"},{name:"Marrom", hex:"#6b4f2c"}],
    images:[
      {src:"https://images.unsplash.com/photo-1552346154-21d32810aba3?q=80&w=1200&auto=format&fit=crop", alt:"Sapatênis Pegada couro preto"},
      {src:"https://images.unsplash.com/photo-1528701800489-20be3c6b3cdc?q=80&w=1200&auto=format&fit=crop", alt:"Detalhe do solado"},
    ],
    price: 239.90,
    oldPrice: 299.90,
    rating: 4.6,
    sku:"172105-PRETO",
    materials:"Couro legítimo; solado em PU",
    heel:"2.5 cm",
    weight:"~320 g",
    sizes: sizesBR.map((s)=>({br:s, stock:!(["33","34","35"].includes(s))})),
    highlights:["Couro macio","Acabamento reforçado","Estilo versátil"],
    description:"Sapatênis em couro com conforto para uso diário e combinações casuais.",
  },
  {
    id:"oly-jogging-100-azul",
    name:"Tênis Olympikus Jogging 100 Azul",
    brand:"Olympikus",
    type:"Tênis",
    gender:"Masculino",
    colors:[{name:"Azul", hex:"#1d4ed8"},{name:"Cinza", hex:"#6b7280"}],
    images:[
      {src:"https://images.unsplash.com/photo-1539185441755-769473a23570?q=80&w=1200&auto=format&fit=crop", alt:"Tênis Olympikus azul"},
      {src:"https://images.unsplash.com/photo-1491553895911-0055eca6402d?q=80&w=1200&auto=format&fit=crop", alt:"Tênis em perspectiva"},
    ],
    price: 189.90,
    oldPrice: 229.90,
    rating: 4.4,
    sku:"OLY-100-AZUL",
    materials:"Têxtil respirável; solado EVA",
    sizes: sizesBR.map((s)=>({br:s, stock:!(["33","34","35","36"].includes(s))})),
    description:"Leve e respirável, ideal para caminhadas urbanas e uso cotidiano.",
  },
  {
    id:"peg-chinelo-131663-marrom",
    name:"Chinelo Pegada 131663 Couro Conforto Marrom",
    brand:"Pegada",
    type:"Chinelo",
    gender:"Masculino",
    colors:[{name:"Marrom", hex:"#7c5e3a"}],
    images:[
      {src:"https://images.unsplash.com/photo-1595341888016-a392ef81b7de?q=80&w=1200&auto=format&fit=crop", alt:"Chinelo de couro marrom"},
    ],
    price: 129.90,
    rating: 4.5,
    sku:"131663-MARROM",
    materials:"Couro com palmilha macia; solado em borracha",
    sizes: sizesBR.map((s)=>({br:s, stock:!(["33","34"].includes(s))})),
    description:"Conforto e resistência para o dia a dia.",
  },
  {
    id:"fer-bota-urban-preta",
    name:"Bota Ferracini Urban Preta",
    brand:"Ferracini",
    type:"Bota",
    gender:"Masculino",
    colors:[{name:"Preto", hex:"#0b0b0c"}],
    images:[
      {src:"https://images.unsplash.com/photo-1514989940723-e8e51635b782?q=80&w=1200&auto=format&fit=crop", alt:"Bota masculina preta"},
    ],
    price: 359.90,
    rating: 4.8,
    sku:"FER-URBAN-PRETA",
    materials:"Couro; forro têxtil; solado borracha",
    sizes: sizesBR.map((s)=>({br:s, stock:!(["33","34","35","36"].includes(s))})),
    description:"Bota urbana para compor looks casuais e robustos.",
  },
];

// ---------- Tipos de filtro ----------
interface Filters {
  q: string;
  gender: "Todos"|"Masculino"|"Feminino"|"Infantil";
  type: "Todos"|"Tênis"|"Bota"|"Sapatênis"|"Chinelo"|"Sandália";
  color: string|"Todas";
  size: string|"Todas";
  sort: "relevancia"|"menor-preco"|"maior-preco"|"melhores-notas";
}

const DEFAULT_FILTERS: Filters = {
  q: "",
  gender: "Todos",
  type: "Todos",
  color: "Todas",
  size: "Todas",
  sort: "relevancia",
};

// ---------- Carrinho (persistência simples) ----------
export type CartItem = { id:string; name:string; price:number; size:string; color?:string; qty:number; image?:string };

function readCart(): CartItem[]{
  try{ return JSON.parse(localStorage.getItem("cart-demo")||"[]"); }catch{ return []; }
}

function writeCart(items:CartItem[]){
  localStorage.setItem("cart-demo", JSON.stringify(items));
}

// ---------- Componente principal ----------
export default function FootwearShopDemo(){
  const [view, setView] = useState<"plp"|"pdp">("plp");
  const [filters, setFilters] = useState<Filters>(DEFAULT_FILTERS);
  const [selected, setSelected] = useState<Product|null>(null);
  const [selectedColor, setSelectedColor] = useState<string>("");
  const [selectedSize, setSelectedSize] = useState<string>("");
  const [cart, setCart] = useState<CartItem[]>([]);
  const [showCart, setShowCart] = useState(false);
  const [cep, setCep] = useState("");
  const [showGuide, setShowGuide] = useState(false);
  const [cookieConsent, setCookieConsent] = useState<string|undefined>(undefined);

  useEffect(()=>{
    setCart(readCart());
    const c = localStorage.getItem("lgpd-consent");
    setCookieConsent(c||undefined);
  },[]);

  useEffect(()=>{ writeCart(cart); },[cart]);

  const filtered = useMemo(()=>{
    let list = [...PRODUCTS];
    if(filters.q.trim()){
      const q = filters.q.toLowerCase();
      list = list.filter(p => [p.name,p.brand,p.type,p.gender,p.sku].join(" ").toLowerCase().includes(q));
    }
    if(filters.gender!=="Todos") list = list.filter(p => p.gender===filters.gender);
    if(filters.type!=="Todos") list = list.filter(p => p.type===filters.type);
    if(filters.color!=="Todas") list = list.filter(p => p.colors.some(c=>c.name===filters.color));
    if(filters.size!=="Todas") list = list.filter(p => p.sizes.some(s=>s.br===filters.size && s.stock));
    switch(filters.sort){
      case "menor-preco": list.sort((a,b)=>a.price-b.price); break;
      case "maior-preco": list.sort((a,b)=>b.price-a.price); break;
      case "melhores-notas": list.sort((a,b)=>b.rating-a.rating); break;
      default: break; // relevância
    }
    return list;
  },[filters]);

  function openPDP(p:Product){
    setSelected(p); setSelectedColor(p.colors[0]?.name||"");
    const firstAvailable = p.sizes.find(s=>s.stock)?.br || "";
    setSelectedSize(firstAvailable);
    setView("pdp"); window.scrollTo({top:0, behavior:"smooth"});
  }

  function addToCart(){
    if(!selected) return;
    if(!selectedSize){ alert("Selecione um tamanho."); return; }
    const item: CartItem = {
      id: `${selected.id}-${selectedSize}-${selectedColor||"unique"}`,
      name: `${selected.name} ${selectedColor?`(${selectedColor})`:""}`.trim(),
      price: selected.price,
      size: selectedSize,
      color: selectedColor,
      qty: 1,
      image: selected.images[0]?.src,
    };
    setCart(prev => {
      const idx = prev.findIndex(i=>i.id===item.id);
      if(idx>=0){ const copy=[...prev]; copy[idx]={...copy[idx], qty: copy[idx].qty+1}; return copy; }
      return [item, ...prev];
    });
    setShowCart(true);
  }

  const subtotal = useMemo(()=> cart.reduce((acc,i)=>acc+i.price*i.qty,0),[cart]);

  function removeItem(id:string){ setCart(prev=>prev.filter(i=>i.id!==id)); }
  function updateQty(id:string, delta:number){
    setCart(prev=>prev.map(i=> i.id===id ? {...i, qty: Math.max(1, i.qty+delta)} : i));
  }

  function acceptCookies(){ localStorage.setItem("lgpd-consent","accepted"); setCookieConsent("accepted"); }
  function declineCookies(){ localStorage.setItem("lgpd-consent","declined"); setCookieConsent("declined"); }

  // ---------- Componentes menores ----------
  const Star = ({filled}:{filled:boolean}) => (
    <svg aria-hidden className={"h-4 w-4 "+(filled?"fill-yellow-500":"fill-gray-300")} viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.802 2.036a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.802-2.036a1 1 0 00-1.176 0l-2.802 2.036c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.88 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/></svg>
  );

  const Rating = ({value}:{value:number}) => {
    const full = Math.round(value);
    return (
      <div className="flex items-center gap-1" aria-label={`Avaliação ${value} de 5`}>
        {Array.from({length:5}).map((_,i)=>(<Star key={i} filled={i<full}/>))}
        <span className="ml-1 text-sm text-gray-600">{value.toFixed(1)}</span>
      </div>
    );
  };

  const Badge = ({children}:{children:React.ReactNode}) => (
    <span className="inline-flex items-center rounded-full bg-emerald-100 px-2 py-0.5 text-xs font-medium text-emerald-700">{children}</span>
  );

  const Section = ({title, children}:{title:string; children:React.ReactNode}) => (
    <section className="mb-8">
      <h3 className="mb-3 text-lg font-semibold">{title}</h3>
      <div>{children}</div>
    </section>
  );

  // ---------- Layout Header ----------
  const Header = () => (
    <header className="sticky top-0 z-30 border-b bg-white/80 backdrop-blur">
      <div className="mx-auto flex max-w-7xl items-center justify-between px-4 py-3">
        <button className="text-left" onClick={()=>{ setView("plp"); setSelected(null); }} aria-label="Ir para a página inicial">
          <div className="text-xl font-extrabold tracking-tight">Calça<strong className="text-emerald-600">DOX</strong></div>
          <div className="text-xs text-gray-500">Calçados • Conforto • Estilo</div>
        </button>
        <div className="flex items-center gap-2">
          <button onClick={()=>setShowCart(true)} className="rounded-xl border px-3 py-2 hover:bg-gray-50" aria-label="Abrir carrinho">
            🛒 <span className="ml-1 text-sm">{cart.reduce((a,b)=>a+b.qty,0)}</span>
          </button>
        </div>
      </div>
    </header>
  );

  // ---------- Filtros (PLP) ----------
  const FiltersBar = () => (
    <div className="grid grid-cols-1 gap-3 rounded-2xl border p-3 sm:grid-cols-2 lg:grid-cols-6">
      <input
        aria-label="Buscar produtos"
        className="w-full rounded-xl border px-3 py-2 focus:outline-none focus:ring-2 focus:ring-emerald-500"
        placeholder="Buscar por nome, marca, SKU..."
        value={filters.q}
        onChange={(e)=>setFilters({...filters, q:e.target.value})}
      />
      <select className="rounded-xl border px-3 py-2" value={filters.gender} onChange={e=>setFilters({...filters, gender:e.target.value as any})}>
        <option>Todos</option><option>Masculino</option><option>Feminino</option><option>Infantil</option>
      </select>
      <select className="rounded-xl border px-3 py-2" value={filters.type} onChange={e=>setFilters({...filters, type:e.target.value as any})}>
        <option>Todos</option><option>Tênis</option><option>Bota</option><option>Sapatênis</option><option>Chinelo</option><option>Sandália</option>
      </select>
      <select className="rounded-xl border px-3 py-2" value={filters.color} onChange={e=>setFilters({...filters, color:e.target.value as any})}>
        <option>Todas</option>
        {Array.from(new Set(PRODUCTS.flatMap(p=>p.colors.map(c=>c.name)))).map(c=>(<option key={c}>{c}</option>))}
      </select>
      <select className="rounded-xl border px-3 py-2" value={filters.size} onChange={e=>setFilters({...filters, size:e.target.value as any})}>
        <option>Todas</option>
        {sizesBR.map(s=>(<option key={s}>{s}</option>))}
      </select>
      <select className="rounded-xl border px-3 py-2" value={filters.sort} onChange={e=>setFilters({...filters, sort:e.target.value as any})}>
        <option value="relevancia">Ordenar: Relevância</option>
        <option value="menor-preco">Menor preço</option>
        <option value="maior-preco">Maior preço</option>
        <option value="melhores-notas">Melhores notas</option>
      </select>
    </div>
  );

  // ---------- Cart Drawer ----------
  const CartDrawer = () => (
    <div className={`fixed inset-0 z-40 ${showCart?"":"pointer-events-none"}`} aria-live="polite">
      {/* backdrop */}
      <div onClick={()=>setShowCart(false)} className={`absolute inset-0 bg-black/30 transition-opacity ${showCart?"opacity-100":"opacity-0"}`} />
      <aside className={`absolute right-0 top-0 h-full w-full max-w-md transform bg-white shadow-2xl transition-transform ${showCart?"translate-x-0":"translate-x-full"}`} role="dialog" aria-label="Carrinho">
        <div className="flex items-center justify-between border-b p-4">
          <h2 className="text-lg font-semibold">Seu carrinho</h2>
          <button onClick={()=>setShowCart(false)} className="rounded-lg border px-2 py-1">Fechar</button>
        </div>
        <div className="flex h-[calc(100%-160px)] flex-col overflow-y-auto p-4">
          {cart.length===0 && <p className="text-sm text-gray-600">Seu carrinho está vazio.</p>}
          <ul className="space-y-4">
            {cart.map(item=> (
              <li key={item.id} className="flex gap-3 rounded-xl border p-3">
                {item.image && <img src={item.image} alt={item.name} className="h-16 w-16 rounded-lg object-cover" loading="lazy" />}
                <div className="flex-1">
                  <div className="flex items-start justify-between gap-2">
                    <div>
                      <div className="font-medium leading-tight">{item.name}</div>
                      <div className="text-xs text-gray-600">Tam. {item.size} {item.color?`• ${item.color}`:""}</div>
                    </div>
                    <button onClick={()=>removeItem(item.id)} className="text-sm text-red-600 hover:underline">Remover</button>
                  </div>
                  <div className="mt-2 flex items-center justify-between">
                    <div className="inline-flex items-center gap-2 rounded-full border px-2 py-1">
                      <button aria-label="Diminuir" onClick={()=>updateQty(item.id,-1)} className="px-2">-</button>
                      <span className="min-w-[1.5rem] text-center">{item.qty}</span>
                      <button aria-label="Aumentar" onClick={()=>updateQty(item.id,1)} className="px-2">+</button>
                    </div>
                    <div className="font-semibold">{currency(item.price*item.qty)}</div>
                  </div>
                </div>
              </li>
            ))}
          </ul>
        </div>
        <div className="border-t p-4">
          <div className="mb-2 flex items-center justify-between text-sm"><span>Subtotal</span><span className="font-semibold">{currency(subtotal)}</span></div>
          <div className="mb-4 text-xs text-gray-600">Frete calculado no checkout. Preços e prazos estimados.</div>
          <button className="w-full rounded-2xl bg-emerald-600 px-4 py-3 font-semibold text-white hover:bg-emerald-700">Finalizar compra (demo)</button>
        </div>
      </aside>
    </div>
  );

  // ---------- Banner LGPD ----------
  const CookieBanner = () => (
    cookieConsent? null : (
      <div className="fixed bottom-3 left-0 right-0 z-30 mx-auto w-[min(48rem,92%)] rounded-2xl border bg-white p-4 shadow-xl">
        <p className="text-sm text-gray-700">Usamos cookies para melhorar sua experiência, analisar tráfego e personalizar conteúdo. Consulte nossa Política de Privacidade. Você aceita?</p>
        <div className="mt-3 flex gap-2">
          <button onClick={acceptCookies} className="rounded-xl bg-emerald-600 px-4 py-2 text-sm font-semibold text-white hover:bg-emerald-700">Aceito</button>
          <button onClick={declineCookies} className="rounded-xl border px-4 py-2 text-sm">Recusar</button>
        </div>
      </div>
    )
  );

  // ---------- PLP (Lista de Produtos) ----------
  const PLP = () => (
    <main className="mx-auto max-w-7xl px-4 pb-16 pt-6">
      <div className="mb-4 flex items-center justify-between">
        <h1 className="text-2xl font-bold tracking-tight">Coleção de Calçados</h1>
        <Badge>Frete grátis a partir de R$ 199</Badge>
      </div>
      <FiltersBar />
      <p className="mt-3 text-sm text-gray-600">{filtered.length} resultado(s)</p>
      <div className="mt-4 grid gap-4 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">
        {filtered.map(p => (
          <article key={p.id} className="group overflow-hidden rounded-2xl border bg-white transition hover:shadow-md">
            <div className="relative aspect-square overflow-hidden">
              <img src={p.images[0]?.src} alt={p.images[0]?.alt||p.name} className="h-full w-full object-cover transition group-hover:scale-105" loading="lazy"/>
              {p.oldPrice && <span className="absolute left-2 top-2 rounded-full bg-red-600 px-2 py-1 text-xs font-semibold text-white">Promoção</span>}
            </div>
            <div className="space-y-2 p-3">
              <div className="text-sm text-gray-500">{p.brand} • {p.type}</div>
              <h2 className="line-clamp-2 font-semibold leading-tight">{p.name}</h2>
              <Rating value={p.rating} />
              <div className="flex items-baseline gap-2">
                <div className="text-lg font-bold">{currency(p.price)}</div>
                {p.oldPrice && <div className="text-sm text-gray-500 line-through">{currency(p.oldPrice)}</div>}
              </div>
              <div className="text-xs text-emerald-700">{parcelamento(p.price)}</div>
              <div className="flex flex-wrap gap-1">
                {p.colors.map(c => (
                  <span key={c.name} title={c.name} aria-label={c.name} className="h-4 w-4 rounded-full border" style={{backgroundColor:c.hex}} />
                ))}
              </div>
              <button onClick={()=>openPDP(p)} className="mt-2 w-full rounded-xl border px-3 py-2 font-medium hover:bg-gray-50">Ver detalhes</button>
            </div>
          </article>
        ))}
      </div>
    </main>
  );

  // ---------- Modal Guia de Medidas ----------
  const GuideModal = ({brand}:{brand:string}) => (
    <div className="fixed inset-0 z-40" role="dialog" aria-label="Guia de Medidas">
      <div onClick={()=>setShowGuide(false)} className="absolute inset-0 bg-black/30" />
      <div className="absolute left-1/2 top-1/2 w-[min(42rem,92%)] -translate-x-1/2 -translate-y-1/2 rounded-2xl bg-white p-4 shadow-2xl">
        <div className="mb-3 flex items-center justify-between">
          <h3 className="text-lg font-semibold">Guia de Medidas — {brand}</h3>
          <button onClick={()=>setShowGuide(false)} className="rounded-lg border px-3 py-1">Fechar</button>
        </div>
        <div className="overflow-x-auto">
          <table className="min-w-full text-sm">
            <thead>
              <tr className="bg-gray-50"><th className="p-2 text-left">BR</th><th className="p-2 text-left">US</th><th className="p-2 text-left">EU</th><th className="p-2 text-left">Comprimento (cm)</th></tr>
            </thead>
            <tbody>
              {(sizeGuide[brand]||sizeGuide["Ramarim"]).map((r,i)=> (
                <tr key={i} className="even:bg-gray-50"><td className="p-2">{r.BR}</td><td className="p-2">{r.US}</td><td className="p-2">{r.EU}</td><td className="p-2">{r.CM}</td></tr>
              ))}
            </tbody>
          </table>
        </div>
        <p className="mt-3 text-xs text-gray-600">* Tabela aproximada para referência. Recomenda-se medir o pé no fim do dia e considerar meias/meia-calça.</p>
      </div>
    </div>
  );

  // ---------- PDP (Detalhe do Produto) ----------
  const PDP = ({p}:{p:Product}) => (
    <main className="mx-auto max-w-7xl px-4 pb-20 pt-6">
      <nav className="mb-3 text-sm text-gray-600">
        <button onClick={()=>setView("plp")} className="underline">Início</button> <span className="mx-1">/</span> <span>{p.type}</span> <span className="mx-1">/</span> <span className="text-gray-900">{p.brand}</span>
      </nav>
      <div className="grid gap-8 lg:grid-cols-2">
        <div>
          <div className="aspect-square overflow-hidden rounded-2xl border">
            <img src={p.images[0]?.src} alt={p.images[0]?.alt||p.name} className="h-full w-full object-cover" />
          </div>
          <div className="mt-2 grid grid-cols-5 gap-2">
            {p.images.map((img, idx)=>(
              <img key={idx} src={img.src} alt={img.alt} className="aspect-square rounded-xl border object-cover" loading="lazy" />
            ))}
          </div>
        </div>
        <div>
          <h1 className="text-2xl font-bold leading-tight">{p.name}</h1>
          <div className="mt-1 flex items-center gap-2"><Rating value={p.rating}/> <Badge>Frete grátis</Badge></div>
          <div className="mt-3 flex items-baseline gap-3">
            <div className="text-2xl font-extrabold">{currency(p.price)}</div>
            {p.oldPrice && <div className="text-lg text-gray-500 line-through">{currency(p.oldPrice)}</div>}
          </div>
          <div className="text-sm text-emerald-700">{parcelamento(p.price)}</div>

          <Section title="Cor">
            <div className="flex flex-wrap gap-2">
              {p.colors.map(c => (
                <button key={c.name} onClick={()=>setSelectedColor(c.name)} className={`flex items-center gap-2 rounded-full border px-3 py-1 ${selectedColor===c.name?"ring-2 ring-emerald-500":""}`}>
                  <span className="h-4 w-4 rounded-full border" style={{backgroundColor:c.hex}} />
                  <span className="text-sm">{c.name}</span>
                </button>
              ))}
            </div>
          </Section>

          <Section title="Tamanho (BR)">
            <div className="grid grid-cols-6 gap-2 sm:grid-cols-8">
              {p.sizes.map(s => (
                <button key={s.br} disabled={!s.stock} onClick={()=>setSelectedSize(s.br)} className={`rounded-xl px-3 py-2 text-sm ${!s.stock?"cursor-not-allowed bg-gray-100 text-gray-400":"border hover:bg-gray-50"} ${selectedSize===s.br?"ring-2 ring-emerald-500":""}`}>{s.br}</button>
              ))}
            </div>
            <div className="mt-2 text-sm">
              <button className="underline" onClick={()=>setShowGuide(true)}>Abrir guia de medidas</button>
            </div>
          </Section>

          <Section title="Calcular frete e prazo">
            <div className="flex items-center gap-2">
              <input value={cep} onChange={(e)=>setCep(formatCEP(e.target.value))} placeholder="Digite seu CEP" aria-label="CEP" className="w-40 rounded-xl border px-3 py-2" />
              <button className="rounded-xl border px-4 py-2">Calcular</button>
              <span className="text-xs text-gray-600">Ex.: 01234-567</span>
            </div>
          </Section>

          <div className="mt-3 flex gap-2">
            <button onClick={addToCart} className="flex-1 rounded-2xl bg-emerald-600 px-4 py-3 font-semibold text-white hover:bg-emerald-700">Adicionar ao carrinho</button>
            <button onClick={()=>{ addToCart(); setShowCart(true); }} className="rounded-2xl border px-4 py-3 font-semibold">Comprar agora</button>
          </div>

          <Section title="Descrição">
            <p className="text-sm text-gray-700">{p.description}</p>
            <ul className="mt-2 list-disc pl-5 text-sm text-gray-700">
              {p.materials && <li><strong>Materiais:</strong> {p.materials}</li>}
              {p.heel && <li><strong>Altura do solado/salto:</strong> {p.heel}</li>}
              {p.weight && <li><strong>Peso aproximado:</strong> {p.weight}</li>}
              <li><strong>SKU:</strong> {p.sku}</li>
            </ul>
          </Section>

          <Section title="Política de Trocas e Devoluções (Resumo)">
            <ul className="list-disc pl-5 text-sm text-gray-700">
              <li>Troca por numeração em até 30 dias após o recebimento;</li>
              <li>Produto sem sinais de uso e com embalagens/etiquetas;</li>
              <li>Devolução por arrependimento em até 7 dias (CDC);</li>
              <li>Instruções completas na página de Política de Trocas.</li>
            </ul>
          </Section>
        </div>
      </div>

      {showGuide && <GuideModal brand={p.brand} />}
    </main>
  );

  return (
    <div className="min-h-screen bg-gradient-to-b from-white to-gray-50">
      <Header />
      {view==="plp" && <PLP />}
      {view==="pdp" && selected && <PDP p={selected} />}
      <CartDrawer />
      <CookieBanner />
      <footer className="border-t bg-white">
        <div className="mx-auto max-w-7xl px-4 py-8 text-sm text-gray-600">
          <div className="flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between">
            <div>
              <div className="font-semibold">CalçaDOX</div>
              <div>© {new Date().getFullYear()} — Demo educacional (Wallace & equipe). Todos os direitos reservados.</div>
            </div>
            <div className="flex gap-4">
              <a href="#" className="hover:underline">Política de Privacidade</a>
              <a href="#" className="hover:underline">Termos de Uso</a>
              <a href="#" className="hover:underline">Trocas & Devoluções</a>
            </div>
          </div>
        </div>
      </footer>
    </div>
  );
}
