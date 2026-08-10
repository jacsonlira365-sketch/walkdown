from pathlib import Path
import json, shutil, zipfile, html as htmlmod

src = Path("/mnt/data/enventus_walkdown_iphone_app")
data_file = Path("/mnt/data/enventus_checklist_data.json")
data = json.loads(data_file.read_text(encoding="utf-8"))

# Create a self-contained version: everything is in one HTML file, making hosting much easier.
template = (src / "index.html").read_text(encoding="utf-8")
embedded = json.dumps(data, ensure_ascii=False, separators=(",", ":"))
single = template.replace("__DATA_JSON__", embedded)

# A clear deployment note is included inside the app help screen.
single = single.replace(
    "Esta é uma versão PWA. Depois de publicar estes arquivos em um endereço HTTPS, abra o endereço no <b>Safari</b> do iPhone",
    "Esta é uma versão PWA. Para instalar como aplicativo no iPhone, publique este arquivo em um endereço HTTPS e abra-o no <b>Safari</b> do iPhone"
)

outdir = Path("/mnt/data/Enventus_Walkdown_iPhone_Ready")
if outdir.exists():
    shutil.rmtree(outdir)
outdir.mkdir(parents=True)

(outdir / "index.html").write_text(single, encoding="utf-8")
for name in ["manifest.json", "sw.js", "icon-180.png", "icon-512.png", "README.txt"]:
    shutil.copy2(src / name, outdir / name)

(outdir / "README.txt").write_text(
"""ENVENTUS WALKDOWN — APLICATIVO PARA IPHONE

Versão: V05
Checklist baseado no PDF 0100-9026_V05 - Enventus Mechanical Walkdown Checklist.

CONTEÚDO
- 25 seções
- 495 itens
- Português + opção de visualizar o inglês original
- OK / PROBLEMA / N/A
- Observações
- Número de série quando aplicável
- Pictures pela câmera/galeria
- Pesquisa e filtros
- Progresso da inspeção
- Salvamento local
- Exportação CSV
- Relatório HTML
- Funcionamento offline após o primeiro carregamento

INSTALAÇÃO NO IPHONE
1. Publique o conteúdo desta pasta em um endereço HTTPS.
2. Abra o endereço no Safari.
3. Toque em Compartilhar.
4. Toque em “Adicionar à Tela de Início”.
5. Abra o ícone “Walkdown”.

IMPORTANTE
Não é possível o ChatGPT instalar diretamente um PWA no Safari do iPhone nem publicar o endereço HTTPS em seu nome. O pacote está pronto para hospedagem.
""", encoding="utf-8"
)

zip_path = Path("/mnt/data/Enventus_Walkdown_iPhone_Ready.zip")
if zip_path.exists():
    zip_path.unlink()
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in outdir.iterdir():
        z.write(p, p.name)

print(f"Aplicativo pronto: {zip_path}")
print(f"Versão autocontida: {outdir / 'index.html'}")
print(f"Checklist incorporado: {len(data['items'])} itens em {len(data['sections'])} seções.")
