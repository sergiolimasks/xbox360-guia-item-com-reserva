# Item do seu plugin no guia do Xbox 360, com reserva em Preferências

Guia para quem faz **plugin de sistema (DashLaunch)** para Xbox 360 e quer pôr um item próprio no **guia**
(botão Xbox).

A ideia:

1. o plugin tenta pôr o item na **aba Início** do guia;
2. se a aba Início estiver **cheia** (por exemplo, com o xbGuard, que enche a aba com os itens dele), o item vai
   para **Configurações › Preferências**, onde sempre sobra espaço.

O item fica num lugar só, nunca nos dois. Nada é gravado em arquivo do sistema: tudo acontece na memória, enquanto o
guia monta as telas.

O código abaixo foi tirado do plugin **cor360** (linha "Ajuste de imagem"). Ele roda no console (RGH, kernel 17559)
junto com o xbGuard e outros plugins que mexem no guia.

---

## Sumário

1. [Como funciona](#1-como-funciona)
2. [Funções do XUI que o XAM exporta](#2-funções-do-xui-que-o-xam-exporta)
3. [Desvio no XuiSceneCreate](#3-desvio-no-xuiscenecreate)
4. [Escolher a tela: Início ou Preferências](#4-escolher-a-tela-início-ou-preferências)
5. [Cabe ou não cabe](#5-cabe-ou-não-cabe)
6. [Criar o item com o visual do guia](#6-criar-o-item-com-o-visual-do-guia)
7. [Ligar a navegação do controle](#7-ligar-a-navegação-do-controle)
8. [Reposicionar quando a aba muda](#8-reposicionar-quando-a-aba-muda)
9. [Tratar o clique](#9-tratar-o-clique)
10. [Cuidados](#10-cuidados)

---

## 1. Como funciona

O guia é feito de **cenas XUI** (`.xur`) que o XAM cria com a função `XuiSceneCreate`. O plugin desvia essa função:
chama a original e, quando a cena criada é uma das que interessam, põe o item dentro dela.

| Tela do guia | Nome da cena | Quando recebe o item |
|---|---|---|
| Aba Início | contém `HomeTabSigned` | Primeira opção, se couber |
| Configurações › Preferências | `Options.xur` | Reserva: só se a aba Início não recebeu |

A aba Início é criada junto com o guia. A página Preferências só é criada quando a pessoa entra nela. Então, quando
`Options.xur` aparece, o plugin já sabe se a aba Início recebeu o item ou não.

```
XuiSceneCreate (desviada)
  └─ chama a original
  └─ cena "...HomeTabSigned..."  -> tenta pôr o item -> g_homeRow = deu certo?
  └─ cena "Options.xur"          -> se !g_homeRow, põe o item ali
```

---

## 2. Funções do XUI que o XAM exporta

O plugin não precisa linkar a biblioteca XUI. As funções já estão no `xam.xex` e são buscadas pelo **ordinal**:

```cpp
template <typename T> static BOOL GRes(HANDLE m, DWORD ord, T* out) {
    PVOID a = 0;
    if (!NT_SUCCESS(XexGetProcedureAddress(m, ord, &a)) || !a) return FALSE;
    *out = (T)a;
    return TRUE;
}

HANDLE xam = NULL;
XexGetModuleHandle("xam.xex", &xam);
```

Ordinais usados nesta técnica:

| Ordinal | Função | Para quê |
|---|---|---|
| 855 | `XuiSceneCreate` | o ponto do desvio |
| 805 / 806 | `XuiCreateObject` / `XuiDestroyObject` | criar e destruir o item |
| 808 | `XuiElementAddChild` | pôr o item dentro da cena |
| 811 / 816 / 817 | `XuiElementGetFirstChild` / `XuiElementGetNext` / `XuiElementGetParent` | percorrer a cena |
| 814 | `XuiElementGetId` | nome de cada elemento |
| 991 / 945 | `XuiElementGetPosition` / `SetPosition` | posição |
| 840 / 839 / 892 | `XuiObjectGetPropertyId` / `XuiObjectGetProperty` / `XuiObjectSetProperty` | ler e mudar propriedades |
| 889 / 890 / 891 | `XUIElementPropVal_Construct` / `Destruct` / `SetString` | valores de propriedade |
| 2093 / 920 / 922 | `XUIElementPropVal_SetFloat` / `_SetBool` / `_SetUint` | valores de propriedade |
| 842 | `XuiRegisterClass` | classe própria do item |
| 807 / 838 | `XuiDynamicCast` / `XuiObjectFromHandle` | pegar o estado do item |
| 863 / 887 | `XuiSendMessage` / `XuiBroadcastMessage` | `XM_INIT` e `XM_SKIN_CHANGED` |
| 917 | `XuiControlGetVisual` | conferir se o visual pegou |
| 918 | `XuiControlGetNavigation` | conferir a navegação |
| 868 / 881 | `XuiSetTimer` / `XuiKillTimer` | reposicionar sozinho |
| 872 | `XuiHandleIsValid` | handle ainda vivo |

Ajuda guardar todas num struct de ponteiros (`g_gx` no cor360) e preencher no boot. Se alguma não for achada,
desista sem desviar nada.

Funções auxiliares para ler e escrever propriedades, usadas no resto do guia:

```cpp
class GProp {   // XUIElementPropVal alinhado, com construtor/destrutor do XAM
public:
    GProp() { g_gx.construct_value(get()); }
    ~GProp() { g_gx.destroy_value(get()); }
    XUIElementPropVal* get() { return (XUIElementPropVal*)m_s; }
private:
    __declspec(align(16)) BYTE m_s[sizeof(XUIElementPropVal)];
};
static BOOL GGet(HXUIOBJ o, LPCWSTR name, GProp* v) {
    DWORD id = 0;
    return g_gx.get_property_id(o, name, &id) >= 0 && g_gx.get_property(o, id, 0, v->get()) >= 0;
}
static BOOL GSetP(HXUIOBJ o, LPCWSTR name, GProp* v) {
    DWORD id = 0;
    return g_gx.get_property_id(o, name, &id) >= 0 && g_gx.set_property(o, id, 0, v->get()) >= 0;
}
static BOOL GStr(HXUIOBJ o, LPCWSTR name, LPCWSTR s) { GProp v; return g_gx.string_value(v.get(), s) >= 0 && GSetP(o, name, &v); }
static BOOL GFlt(HXUIOBJ o, LPCWSTR name, float f) { GProp v; g_gx.float_value(v.get(), f); return GSetP(o, name, &v); }
static BOOL GBool(HXUIOBJ o, LPCWSTR name, BOOL b) { GProp v; g_gx.bool_value(v.get(), b); return GSetP(o, name, &v); }

// x, y, largura, altura
static BOOL GRect(HXUIOBJ o, float* r) {
    D3DXVECTOR3 p; GProp w, h;
    if (g_gx.position(o, &p) < 0 || !GGet(o, L"Width", &w) || !GGet(o, L"Height", &h) ||
        w.get()->type != XUI_EPT_FLOAT || h.get()->type != XUI_EPT_FLOAT) return FALSE;
    r[0] = p.x; r[1] = p.y; r[2] = w.get()->fVal; r[3] = h.get()->fVal;
    return TRUE;
}
static BOOL GShown(HXUIOBJ o) {
    GProp sv;
    if (GGet(o, L"Show", &sv) && sv.get()->type == XUI_EPT_BOOL) return sv.get()->bVal;
    return TRUE;
}
```

---

## 3. Desvio no XuiSceneCreate

Assinatura:

```cpp
typedef HRESULT (*PFN_SCENECREATE)(LPCWSTR base, LPCWSTR path, void* data, HXUIOBJ* scene);
```

O cor360 usa um desvio de 4 instruções: copia as 4 primeiras instruções da função para um trampolim (realocando
desvios relativos), escreve `lis/ori/mtctr/bctr` para o gancho e volta pelo trampolim. Use o método de desvio que
você já usa. O que importa aqui:

- **Instale antes do guia abrir pela primeira vez.** O guia é criado uma vez e fica na memória. Se o desvio entrar
  depois, as cenas já existem e o item não aparece até reiniciar. O cor360 instala uns **10 s** depois do boot.
- **Outros plugins também desviam essa função** (radio360, xbGuard...). Desvio encadeado funciona: cada um chama o
  anterior. Mas nunca escreva no início da função ao mesmo tempo que outro plugin. O cor360 escreve primeiro `b .`
  (`0x48000000`) na 1ª instrução, troca as outras 3 e só depois a 1ª. Se encontrar `0x48000000` lá, outro plugin
  está no meio da troca: espere e tente de novo.
- Limpe o cache das instruções (`__dcbst` + `KeFlushCacheRange` + `__isync`) depois de escrever.

---

## 4. Escolher a tela: Início ou Preferências

```cpp
static BOOL g_homeRow;   // a aba Início recebeu o item

static LPCWSTR BaseName(LPCWSTR path) {
    LPCWSTR name = path;
    for (LPCWSTR q = path; *q; ++q) if (*q == L'/' || *q == L'\\' || *q == L'#') name = q + 1;
    return name;
}

static HRESULT HookSceneCreate(LPCWSTR base, LPCWSTR path, void* data, HXUIOBJ* scene) {
    HRESULT r = ((PFN_SCENECREATE)g_dScene.tramp)(base, path, data, scene);   // a original primeiro
    if (SUCCEEDED(r) && scene && *scene && path) {
        LPCWSTR name = BaseName(path);
        if (wcsstr(name, L"HomeTabSigned")) {
            g_homeRow = InjectList(*scene, "aba Inicio");          // 1ª opção
        } else if (wcscmp(name, L"Options.xur") == 0) {
            if (!g_homeRow) InjectList(*scene, "Preferencias");   // reserva
        }
    }
    return r;
}
```

Sempre chame a função original primeiro e devolva o resultado dela sem mudar. Se algo der errado no seu código, o
guia segue normal, só sem o item.

---

## 5. Cabe ou não cabe

A conta é feita pela posição dos itens que já estão na tela:

1. **`LastShown`** acha o último botão visível (o mais de baixo). Só conta o que parece um botão da lista: altura
   entre 20 e 40, largura entre 200 e 400, com `Id`, `NavDown` e `Text`, e sem filhos. Assim, painéis como o das
   temperaturas ficam de fora.
2. **`FreeLimit`** acha até onde vai o espaço livre: a altura da tela, ou o topo do primeiro elemento visível que fica
   abaixo da lista (o que vier antes).
3. O item tem **28** de altura. Se `fim do último botão + 28` passar do limite, a tela está **cheia**.

```cpp
// Último botão visível da tela (o mais de baixo), fora o nosso item.
static HXUIOBJ LastShown(HXUIOBJ parent, HXUIOBJ skip, float* bottom, float* x, float* w) {
    HXUIOBJ c = 0, best = 0; float by = -1; int nch = 0;
    if (g_gx.first(parent, &c) < 0) return 0;
    while (c) {
        if (++nch > 40) return 0;
        float r[4];
        if (c != skip && GShown(c) && GRect(c, r) && r[3] >= 20 && r[3] <= 40 && r[2] >= 200 && r[2] <= 400 && r[1] + r[3] > by) {
            LPCWSTR id = 0; GProp nd, tx; HXUIOBJ kid = 0;
            if (g_gx.id(c, &id) >= 0 && id && *id && GGet(c, L"NavDown", &nd) && nd.get()->type == XUI_EPT_STRING &&
                GGet(c, L"Text", &tx) && tx.get()->type == XUI_EPT_STRING && !(g_gx.first(c, &kid) >= 0 && kid)) {
                best = c; by = r[1] + r[3]; *x = r[0]; *w = r[2];
            }
        }
        HXUIOBJ s = 0; if (g_gx.next(c, &s) < 0) break; c = s;
    }
    *bottom = by;
    return best;
}

// Até onde o item pode ir: altura da tela ou o topo do 1º elemento visível abaixo da lista.
static float FreeLimit(HXUIOBJ parent, HXUIOBJ skip, float bottom) {
    float pr[4]; if (!GRect(parent, pr)) return -1;
    float lim = pr[3];
    HXUIOBJ c = 0; int n = 0;
    if (g_gx.first(parent, &c) < 0) return lim;
    while (c && ++n <= 40) {
        float r[4];
        if (c != skip && GShown(c) && GRect(c, r) && r[1] >= bottom - 0.5f && r[1] < lim) lim = r[1];
        HXUIOBJ s = 0; if (g_gx.next(c, &s) < 0) break; c = s;
    }
    return lim;
}

static BOOL InjectList(HXUIOBJ tab, const char* where) {
    if (GFind(tab, L"MeuPluginRow")) return TRUE;              // já está ali
    float bottom = -1, x = 0, w = 323;
    HXUIOBJ last = LastShown(tab, 0, &bottom, &x, &w);
    if (!last) return FALSE;                                     // tela sem lista reconhecível
    float lim = FreeLimit(tab, 0, bottom);
    if (bottom + 28 > lim + 0.5f) return FALSE;                  // CHEIA: quem chamou usa a reserva
    RowState* st = MakeRow(tab, last, x, bottom, w);            // seção 6
    if (!st) return FALSE;
    st->y = bottom;
    if (!RowLink(st, last) || FAILED(g_gx.set_timer(st->obj, kRowTimer, 500))) {   // seções 7 e 8
        if (st->above) GStr(st->above, L"NavDown", st->aboveDown);
        g_gx.destroy(st->obj);
        return FALSE;
    }
    return TRUE;
}
```

Valores de referência medidos no console (kernel 17559):

| Tela | Itens | Situação |
|---|---|---|
| Aba Configurações, sem perfil | 5 | sobra espaço |
| Aba Configurações, com perfil | 7 | cheia |
| Configurações › Preferências | 6 | meia tela livre, sempre cabe |
| Aba Início com xbGuard | itens do xbGuard | cheia |

**Não fixe números de itens no código.** Use a conta por posição: ela se adapta ao dash, ao perfil logado e aos
outros plugins.

`GFind` é uma busca recursiva por `Id` (com limite de profundidade e de quantidade de elementos):

```cpp
static HXUIOBJ GFind(HXUIOBJ root, LPCWSTR want, DWORD depth, DWORD* left) {
    if (!root || !*left || depth > 16) return 0;
    --*left;
    LPCWSTR id = 0;
    if (g_gx.id(root, &id) >= 0 && id && wcscmp(id, want) == 0) return root;
    HXUIOBJ c = 0;
    if (g_gx.first(root, &c) < 0) return 0;
    while (c && *left) {
        HXUIOBJ f = GFind(c, want, depth + 1, left);
        if (f) return f;
        HXUIOBJ n = 0;
        if (g_gx.next(c, &n) < 0) return 0;
        c = n;
    }
    return 0;
}
static HXUIOBJ GFind(HXUIOBJ root, LPCWSTR id) { DWORD left = 256; return GFind(root, id, 0, &left); }
```

---

## 6. Criar o item com o visual do guia

O item é um **painel de classe própria** (para receber timer e clique) com um **botão XUI** dentro. O botão copia o
`Visual` do último botão da tela, então fica igual aos itens nativos em qualquer tema.

```cpp
struct RowState {
    BOOL used;
    HXUIOBJ obj, btn, above;       // above: item logo acima (o NavDown dele aponta pra nós)
    WCHAR aboveDown[96];           // NavDown original do "above", pra devolver
    float y;
};
static RowState g_rows[4];
static XUIClass g_rowClass; static HXUICLASS g_rowClassH; static BOOL g_rowRegTried;
static const DWORD kRowTimer = 0x4D505231;   // qualquer valor único do seu plugin

static HRESULT APIENTRY RowCreate(HXUIOBJ, void** inst) {
    for (int i = 0; i < 4; i++) if (!g_rows[i].used) {
        memset(&g_rows[i], 0, sizeof(RowState)); g_rows[i].used = TRUE; g_rows[i].y = -1; *inst = &g_rows[i]; return S_OK;
    }
    return E_OUTOFMEMORY;
}
static HRESULT APIENTRY RowDestroy(void* inst) { if (inst) ((RowState*)inst)->used = FALSE; return S_OK; }

static BOOL RegisterRowClass() {
    if (g_rowRegTried) return g_rowClassH != 0;
    g_rowRegTried = TRUE;
    memset(&g_rowClass, 0, sizeof(g_rowClass));
    g_rowClass.szClassName = L"MeuPluginRow";
    g_rowClass.szBaseClassName = XUI_CLASS_SCENE;
    g_rowClass.Methods.CreateInstance = RowCreate;
    g_rowClass.Methods.DestroyInstance = RowDestroy;
    g_rowClass.Methods.ObjectProc = RowProc;                   // seções 8 e 9
    return SUCCEEDED(g_gx.register_class(&g_rowClass, &g_rowClassH)) && g_rowClassH;
}

static BOOL GInit(HXUIOBJ o) { XUIMessage m; XUIMessageInit d; XuiMessageInit(&m, &d, 0); return g_gx.send(o, &m) >= 0; }
static BOOL GConf(HXUIOBJ o, LPCWSTR id, float w, float h, float x, float y) {
    D3DXVECTOR3 p(x, y, 0);
    return GStr(o, L"Id", id) && GFlt(o, L"Width", w) && GFlt(o, L"Height", h) && g_gx.set_position(o, &p) >= 0;
}

static RowState* MakeRow(HXUIOBJ parent, HXUIOBJ like, float x, float y, float w) {
    if (!RegisterRowClass()) return 0;
    WCHAR visual[64] = L"XuiButtonGuide";                      // padrão se não der pra copiar
    GProp vis;
    if (like && GGet(like, L"Visual", &vis) && vis.get()->type == XUI_EPT_STRING && vis.get()->szVal &&
        vis.get()->szVal[0] && wcslen(vis.get()->szVal) < 64) wcscpy(visual, vis.get()->szVal);
    HXUIOBJ panel = 0, btn = 0;
    if (g_gx.create(L"MeuPluginRow", &panel) < 0 || !panel) return 0;
    if (g_gx.create(XUI_CLASS_BUTTON, &btn) < 0 || !btn) { g_gx.destroy(panel); return 0; }
    if (!GConf(panel, L"MeuPluginRow", w, 28, x, y) || !GConf(btn, L"MeuPluginBtn", w, 28, 0, 0) ||
        !GStr(btn, L"Visual", visual) || !GStr(btn, L"Text", L"Meu plugin") ||
        !GStr(btn, L"NavUp", L"") || !GStr(btn, L"NavDown", L"") || !GStr(btn, L"NavLeft", L"") || !GStr(btn, L"NavRight", L"") ||
        g_gx.add_child(panel, btn) < 0) { g_gx.destroy(btn); g_gx.destroy(panel); return 0; }
    if (g_gx.add_child(parent, panel) < 0) { g_gx.destroy(panel); return 0; }
    BOOL ok = GInit(btn) && GInit(panel);
    if (ok) {                                                    // aplica o visual e confere
        XUIMessage m; XuiMessage(&m, XM_SKIN_CHANGED);
        HXUIOBJ v = 0;
        ok = g_gx.broadcast(panel, &m) >= 0 && g_gx.visual(btn, &v) >= 0 && v;
    }
    RowState* st = 0; HXUIOBJ impl = ok ? g_gx.cast(panel, g_rowClassH) : 0;
    if (!impl || g_gx.instance(impl, (void**)&st) < 0 || !st || st->btn != btn) { g_gx.destroy(panel); return 0; }
    return st;
}
```

Troque `MeuPluginRow`, `MeuPluginBtn` e o texto pelos do seu plugin. **Os `Id` precisam ser únicos.** Se dois
plugins usarem o mesmo, um acha o item do outro e não cria o seu.

---

## 7. Ligar a navegação do controle

Sem isto o item aparece, mas o direcional não chega nele. O botão de cima passa a descer para o item, e o item sobe
para ele. O `NavDown` original é guardado para devolver depois.

```cpp
static BOOL ParentPath(HXUIOBJ o, WCHAR* out, int cap) {   // caminho relativo "..\\<Id>"
    LPCWSTR id = 0;
    if (g_gx.id(o, &id) < 0 || !id || !*id || (int)wcslen(id) + 4 > cap || wcschr(id, L'\\') || wcschr(id, L'/')) return FALSE;
    _snwprintf(out, cap - 1, L"..\\%s", id); out[cap - 1] = 0;
    return TRUE;
}

static BOOL RowLink(RowState* r, HXUIOBJ above) {
    if (r->above == above) return TRUE;
    if (r->above && g_gx.valid(r->above)) GStr(r->above, L"NavDown", r->aboveDown);   // devolve a do anterior
    r->above = 0;
    GProp oldDown; WCHAR upPath[96];
    if (!ParentPath(above, upPath, 96) || !GGet(above, L"NavDown", &oldDown) || oldDown.get()->type != XUI_EPT_STRING) return FALSE;
    wcsncpy(r->aboveDown, oldDown.get()->szVal ? oldDown.get()->szVal : L"", 95); r->aboveDown[95] = 0;
    if (!GStr(r->btn, L"NavUp", upPath) || !GStr(above, L"NavDown", L"MeuPluginRow\\MeuPluginBtn")) {
        GStr(above, L"NavDown", r->aboveDown); return FALSE;
    }
    // confere que a navegação ligou de verdade; se não, desfaz
    if (g_gx.navigation(above, XUI_CONTROL_NAVIGATE_DOWN, FALSE, FALSE) != r->btn ||
        g_gx.navigation(r->btn, XUI_CONTROL_NAVIGATE_UP, FALSE, FALSE) != above) {
        GStr(above, L"NavDown", r->aboveDown); return FALSE;
    }
    r->above = above;
    return TRUE;
}
```

---

## 8. Reposicionar quando a aba muda

Algumas telas escondem ou mostram itens depois de criadas (por exemplo, quando a pessoa entra no perfil). Um timer de
500 ms refaz a conta: move o item para baixo do último botão visível, religa a navegação e esconde o item se não couber
mais.

```cpp
static void RowPlace(RowState* r) {
    HXUIOBJ parent = 0;
    if (g_gx.parent(r->obj, &parent) < 0 || !parent) return;
    float bottom = -1, x = 0, w = 323;
    HXUIOBJ last = LastShown(parent, r->obj, &bottom, &x, &w);
    if (!last) return;
    BOOL fits = bottom + 28 <= FreeLimit(parent, r->obj, bottom) + 0.5f;
    if (!fits) { GBool(r->obj, L"Show", FALSE); return; }
    if (bottom != r->y) { D3DXVECTOR3 p(x, bottom, 0); g_gx.set_position(r->obj, &p); r->y = bottom; }
    GBool(r->obj, L"Show", TRUE);
    RowLink(r, last);
}
```

---

## 9. Tratar o clique

```cpp
static HRESULT APIENTRY RowProc(HXUIOBJ obj, XUIMessage* m, void* inst) {
    RowState* r = (RowState*)inst;
    if (!r || !m) return S_OK;
    if (m->dwMessage == XM_INIT) {
        r->obj = obj; r->btn = GFind(obj, L"MeuPluginBtn");
    } else if (m->dwMessage == XM_TIMER && m->pvData && m->cbData >= sizeof(XUIMessageTimer) &&
               ((XUIMessageTimer*)m->pvData)->nId == kRowTimer) {
        if (r->btn) RowPlace(r);
    } else if (m->dwMessage == XM_DESTROY) {
        g_gx.kill_timer(obj, kRowTimer);
    } else if (m->dwMessage == XM_NOTIFY && m->pvData && m->cbData >= sizeof(XUINotify)) {
        XUINotify* nt = (XUINotify*)m->pvData;
        if (nt->dwNotify == XN_PRESS && nt->hObjSource == r->btn) {
            AbrirMinhaTela(r->obj);                            // o que o seu item faz
            m->bHandled = TRUE;
        }
    }
    return S_OK;
}
```

Para abrir uma página própria por cima do guia, suba pelos pais do item até o primeiro elemento que tem a
propriedade `OpenType`. Na aba Início, é o `HUDScene` do guia principal (`GuideMain.xur`). Em Preferências, é a
própria página. Então use `XuiSceneNavigateForward` (ordinal 858) a partir dele. É assim que a mesma função de abrir
funciona nos dois lugares.

---

## 10. Cuidados

- **Trava contra travamento no boot.** Mexer no guia de um jeito errado pode travar o console toda vez que o guia
  abre. O cor360 cria um arquivo `GUIA.FLAG` antes da 1ª inserção do boot e apaga 10 s depois que deu certo. Se no
  boot seguinte o arquivo ainda existir, o Xbox travou no meio: o plugin cria `SEMGUIA.FLAG` e não mexe mais no guia
  até alguém apagar esse arquivo. Faça algo parecido.
- **Nunca mude o retorno da `XuiSceneCreate`.** Se falhar, desfaça o que fez (destrua o item, devolva o `NavDown`) e
  deixe a cena como estava.
- **Memória do sistema.** Todo plugin do `launch.ini` divide a mesma memória com XAM, guia e Live. Com vários plugins
  ela acaba e a Live falha. Use buffers pequenos e `ExAllocatePool`/`ExFreePool` para o que é temporário.
- **Mais de um plugin usando esta técnica.** O primeiro a rodar fica com o espaço. O segundo vê a tela cheia e vai
  para a reserva. Se os dois caírem em Preferências, o segundo não cabe, porque o item do primeiro (um painel com filho)
  não entra na conta de `LastShown`, mas entra na de `FreeLimit`. Aí ele não aparece, mas também não fica por cima do
  outro. Se quiser empilhar, faça o `LastShown` aceitar também os painéis de outros plugins.
- **Descubra a estrutura das telas no seu dash.** Ajuda logar a árvore da cena (`Id`, posição, tamanho, visível) na
  1ª vez que cada tela é criada. Foi assim que os nomes e as medidas desta página foram achados.

---

Feito a partir do plugin cor360. Pode usar e adaptar no seu plugin.
