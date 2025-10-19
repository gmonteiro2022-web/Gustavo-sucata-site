// JG Sucatas Eletrônicas - Single-file React component (Tailwind CSS) // How to use: // 1) Paste this file into a React project (e.g., create-react-app or Next.js page). // 2) Make sure Tailwind CSS is configured in the project (this component uses Tailwind classes). // 3) Replace placeholder images (imageUrl) with your real photos of boards. // 4) Customize colors, texts and contact info below.

import React, {useState} from "react";

const BRAND = { name: "JG Sucatas Eletrônicas", tagline: "Compra e reciclagem de placas eletrônicas", primary: "bg-[#0f766e]", // teal-700 background accent: "text-[#f59e0b]", // amber accent };

const CATALOG = [ { id: 1, title: "Placa-mãe PC (SMD)", category: "Computadores", condition: "Componente", imageUrl: "https://source.unsplash.com/collection/190727/800x600?sig=1" }, { id: 2, title: "Placa de TV", category: "TVs/Displays", condition: "Inteira", imageUrl: "https://source.unsplash.com/collection/190727/800x600?sig=2" }, { id: 3, title: "Placa de celular", category: "Celulares", condition: "Com falha", imageUrl: "https://source.unsplash.com/collection/190727/800x600?sig=3" }, { id: 4, title: "Fonte SMPS", category: "Fontes", condition: "Inteira", imageUrl: "https://source.unsplash.com/collection/190727/800x600?sig=4" }, { id: 5, title: "Placa de áudio", category: "Áudio", condition: "Componente", imageUrl: "https://source.unsplash.com/collection/190727/800x600?sig=5" }, { id: 6, title: "Placa industrial", category: "Industrial", condition: "Inteira", imageUrl: "https://source.unsplash.com/collection/190727/800x600?sig=6" }, ];

export default function JGSucatasWebsite() { const [query, setQuery] = useState(""); const [selected, setSelected] = useState(null); const filtered = CATALOG.filter(item => ( item.title.toLowerCase().includes(query.toLowerCase()) || item.category.toLowerCase().includes(query.toLowerCase()) ));

return ( <div className="min-h-screen font-sans antialiased bg-gray-50 text-gray-800"> {/* Header /} <header className={sticky top-0 z-30 shadow-sm ${BRAND.primary} text-white}> <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8"> <div className="flex items-center justify-between h-16"> <div className="flex items-center gap-4"> {/ Logo */} <a href="#home" className="flex items-center gap-3"> <svg width="46" height="46" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg" className="rounded-full bg-white p-1"> <rect width="64" height="64" rx="12" fill="#ffffff"/> <path d="M12 36 L28 20" stroke="#0f766e" strokeWidth="3" strokeLinecap="round"/> <path d="M28 20 L44 36" stroke="#0f766e" strokeWidth="3" strokeLinecap="round"/> <text x="32" y="46" textAnchor="middle" fontSize="12" fill="#0f766e" fontWeight="700">JG</text> </svg> <div> <div className="text-lg font-bold">{BRAND.name}</div> <div className="text-xs opacity-80">{BRAND.tagline}</div> </div> </a> </div>

<nav className="hidden md:flex items-center gap-6">
          <a href="#services" className="hover:underline">Serviços</a>
          <a href="#catalog" className="hover:underline">Catálogo</a>
          <a href="#about" className="hover:underline">Sobre</a>
          <a href="#contact" className="hover:underline">Contato</a>
        </nav>

        <div className="flex items-center gap-3">
          <a href="#contact" className="hidden md:inline-block px-4 py-2 bg-white text-[#0f766e] rounded-md font-medium shadow-sm">Fale conosco</a>
          <button className="md:hidden p-2 rounded-md bg-white text-[#0f766e]" aria-label="Abrir menu">☰</button>
        </div>
      </div>
    </div>
  </header>

  {/* Hero */}
  <section id="home" className="py-16">
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
      <div>
        <h1 className="text-3xl sm:text-4xl font-extrabold leading-tight">JG Sucatas Eletrônicas — Compra de Placas e Reciclagem Profissional</h1>
        <p className="mt-4 text-lg text-gray-700">Compramos placas eletrônicas, sucata eletrônica e componentes SMD. Pagamento justo, coleta local e avaliação técnica. Transformamos sucata em valor — rápido e seguro.</p>

        <div className="mt-6 flex gap-3">
          <a href="#catalog" className="px-5 py-3 rounded-md bg-[#0f766e] text-white font-semibold shadow">Ver catálogo</a>
          <a href="#contact" className="px-5 py-3 rounded-md border border-gray-300">Solicitar orçamento</a>
        </div>

        <ul className="mt-6 grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm text-gray-700">
          <li>✅ Avaliação técnica gratuita</li>
          <li>✅ Compramos lotes e pequenas quantidades</li>
          <li>✅ Pagamento imediato</li>
          <li>✅ Logística para retirada</li>
        </ul>
      </div>

      <div className="order-first lg:order-last">
        <div className="rounded-xl overflow-hidden shadow-lg bg-white">
          <img src="https://source.unsplash.com/900x700/?electronics,pcb" alt="PCBs" className="w-full h-80 object-cover" />
        </div>
      </div>
    </div>
  </section>

  {/* Services */}
  <section id="services" className="py-12 bg-white">
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <h2 className="text-2xl font-bold">Nossos serviços</h2>
      <p className="mt-2 text-gray-600">Soluções completas para quem tem sucata eletrônica ou placas para vender.</p>

      <div className="mt-6 grid grid-cols-1 md:grid-cols-3 gap-6">
        <div className="p-5 border rounded-lg">
          <h3 className="font-semibold">Compra de placas</h3>
          <p className="mt-2 text-sm text-gray-600">Compramos placas de computadores, celulares, TV, áudio e industriais — lotes ou unidades.</p>
        </div>
        <div className="p-5 border rounded-lg">
          <h3 className="font-semibold">Avaliação técnica</h3>
          <p className="mt-2 text-sm text-gray-600">Analisamos o estado das placas e identificamos componentes valiosos (ICs, conectores, etc.).</p>
        </div>
        <div className="p-5 border rounded-lg">
          <h3 className="font-semibold">Logística e retirada</h3>
          <p className="mt-2 text-sm text-gray-600">Oferecemos retirada local com agendamento e parceiros para grandes volumes.</p>
        </div>
      </div>
    </div>
  </section>

  {/* Catalog */}
  <section id="catalog" className="py-12">
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div className="flex items-center justify-between">
        <div>
          <h2 className="text-2xl font-bold">Catálogo de placas</h2>
          <p className="mt-1 text-sm text-gray-600">Fotos e classificação das placas que costumamos comprar.</p>
        </div>
        <div className="flex items-center gap-2">
          <input type="text" placeholder="Buscar por título ou categoria" value={query} onChange={(e) => setQuery(e.target.value)} className="px-3 py-2 border rounded-md" />
        </div>
      </div>

      <div className="mt-6 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
        {filtered.map(item => (
          <div key={item.id} className="bg-white rounded-lg overflow-hidden shadow">
            <button onClick={() => setSelected(item)} className="block w-full text-left">
              <img src={item.imageUrl} alt={item.title} className="w-full h-44 object-cover" />
              <div className="p-4">
                <h3 className="font-semibold">{item.title}</h3>
                <p className="text-sm text-gray-600 mt-1">{item.category} • {item.condition}</p>
                <div className="mt-3 flex items-center justify-between">
                  <span className="text-sm text-gray-700">ID: {item.id}</span>
                  <span className="text-sm font-medium {BRAND.accent}">Solicitar preço</span>
                </div>
              </div>
            </button>
          </div>
        ))}
      </div>

    </div>
  </section>

  {/* Selected modal */}
  {selected && (
    <div className="fixed inset-0 z-40 flex items-center justify-center bg-black/50 p-4">
      <div className="max-w-3xl w-full bg-white rounded-lg overflow-hidden shadow-lg">
        <div className="flex justify-between items-center p-4 border-b">
          <h3 className="font-semibold">{selected.title}</h3>
          <button onClick={() => setSelected(null)} className="text-gray-600">Fechar ✕</button>
        </div>
        <div className="p-4 grid grid-cols-1 md:grid-cols-2 gap-4">
          <img src={selected.imageUrl} alt={selected.title} className="w-full h-64 object-cover rounded" />
          <div>
            <p className="text-sm text-gray-700">Categoria: {selected.category}</p>
            <p className="text-sm text-gray-700 mt-2">Condição: {selected.condition}</p>
            <p className="text-sm text-gray-700 mt-4">Descrição: Substitua este texto pelo estado detalhado da placa (ex.: componentes faltantes, área danificada, se tem ICs valiosos, etc.).</p>

            <div className="mt-6">
              <a href="#contact" className="inline-block px-4 py-2 rounded-md bg-[#0f766e] text-white">Solicitar avaliação</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  )}

  {/* About */}
  <section id="about" className="py-12 bg-white">
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
      <div>
        <h2 className="text-2xl font-bold">Sobre JG Sucatas</h2>
        <p className="mt-3 text-gray-700">Somos uma empresa especializada na compra e reciclagem de placas eletrônicas. Com experiência técnica, garantimos avaliação segura das peças e destinação correta para reaproveitamento ou descarte conforme normas ambientais.</p>

        <ul className="mt-4 text-sm text-gray-700 space-y-2">
          <li>• Atendimento para empresas e particulares</li>
          <li>• Transparência na avaliação</li>
          <li>• Documentação e recibos para grandes volumes</li>
        </ul>
      </div>

      <div>
        <div className="rounded-lg overflow-hidden shadow">
          <img src="https://source.unsplash.com/800x600/?recycling,electronics" alt="Reciclagem" className="w-full h-56 object-cover" />
        </div>
      </div>
    </div>
  </section>

  {/* Contact */}
  <section id="contact" className="py-12">
    <div className="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
      <h2 className="text-2xl font-bold">Contato e orçamento</h2>
      <p className="mt-2 text-sm text-gray-600">Preencha o formulário ou use os contatos diretos para solicitar avaliação e proposta.</p>

      <form className="mt-6 grid grid-cols-1 gap-4">
        <input className="px-4 py-3 border rounded" placeholder="Nome / Empresa" />
        <input className="px-4 py-3 border rounded" placeholder="Telefone / WhatsApp" />
        <input className="px-4 py-3 border rounded" placeholder="E-mail (opcional)" />
        <textarea className="px-4 py-3 border rounded" placeholder="Descrição do lote (quantidade, tipo de placas, localização)"></textarea>
        <div className="flex gap-3">
          <button type="button" className="px-4 py-3 rounded bg-[#0f766e] text-white font-medium">Enviar</button>
          <button type="button" className="px-4 py-3 rounded border">Ligar agora</button>
        </div>
      </form>

      <div className="mt-6 text-sm text-gray-600">
        <p>Endereço: Insira seu endereço aqui.</p>
        <p>WhatsApp: Insira número</p>
        <p>E-mail: contato@jgsucatas.com (exemplo)</p>
      </div>
    </div>
  </section>

  {/* Footer */}
  <footer className="bg-gray-900 text-gray-200 py-6">
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-4">
      <div>
        <div className="font-semibold">{BRAND.name}</div>
        <div className="text-sm opacity-80">© {new Date().getFullYear()} {BRAND.name}. Todos os direitos reservados.</div>
      </div>
      <div className="text-sm opacity-80">Feito com foco na reciclagem eletrônica • Política de privacidade</div>
    </div>
  </footer>
</div>

); }

