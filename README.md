#!/usr/bin/env python3
"""Génère tous les SVG du profil. Modifie CONFIG puis lance : python generate.py"""
import json, os, io, random, urllib.request
from pathlib import Path
from xml.sax.saxutils import escape as e

# ───────────── CONFIG ─────────────
USER = "omarkortas"
NAME = "OMAR"
TAGLINE = "Computer Engineer & Full-Stack Developer, building secure web and mobile apps"
PLACE = "Akouda, Sousse, Tunisia"
LOG = [  # (message, date) du plus récent au plus ancien
    ("building production-grade, secure web apps", "now"),
    ("started MSc Network Services & Security at ISITCom", "2025"),
    ("shipped Zoomy: web + mobile delivery platform", ""),
    ("designed an RBAC system for BusSoftware", ""),
    ("completed 3 internships: full-stack + security", ""),
    ("init: BSc Computer Engineering at ISITCom", "2022"),
]
STACK = [("javascript","JavaScript"),("typescript","TypeScript"),("react","React"),("nextdotjs","Next.js"),
    ("nestjs","NestJS"),("nodedotjs","Node.js"),("laravel","Laravel"),("php","PHP"),
    ("python","Python"),("tailwindcss","Tailwind"),("mysql","MySQL"),("mongodb","MongoDB"),
    ("postgresql","Postgres"),("docker","Docker"),("git","Git"),("linux","Linux")]
PROJECTS = [  # (fichier, titre, ligne 1, ligne 2, technos)
    ("zoomy","zoomy-delivery","Delivery platform on web and mobile: JWT, RBAC,","payments, invoicing and real-time tracking.","NestJS, Next.js, React Native, MySQL"),
    ("rbac","bussoftware-rbac","Granular access control for a transport app:","least privilege, central roles, security audits.","Node.js, RBAC"),
    ("portfolio","omarportfolio","My portfolio: responsive, dark mode,","smooth animations, deployed on Vercel.","Next.js, Tailwind, TypeScript"),
    ("valorant","valorant-tracker","Player stats from the Riot API:","live matches, ranks and performance.","React, REST API"),
]
LINKS = [("github","GitHub"),("linkedin","LinkedIn"),("gmail","Email"),("vercel","Portfolio")]
# ──────────────────────────────────

ROOT = Path(__file__).parent
OUT = ROOT/"assets"; OUT.mkdir(exist_ok=True)
ICONS = json.loads((ROOT/"icons.json").read_text())
BG, RED, DIM, DARK, INK, MUTE = "#0a0507", "#ff1f3d", "#8c1024", "#2a0a11", "#f3e9ea", "#8d777b"
random.seed(7)

def svg(name, w, h, body):
    css = (f"text{{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;fill:{INK}}}"
           f".m{{fill:{MUTE}}}.r{{fill:{RED}}}.b{{font-weight:700}}"
           ".p{animation:p .5s ease-out both}@keyframes p{from{opacity:0}}"
           ".g{animation:g 1s cubic-bezier(.2,.8,.2,1) both;transform-box:fill-box;transform-origin:bottom}"
           "@keyframes g{from{transform:scaleY(0)}}"
           "@media (prefers-reduced-motion:reduce){*{animation:none!important}}")
    (OUT/f"{name}.svg").write_text(f'<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {w} {h}" width="{w}" height="{h}"><style>{css}</style><rect width="{w}" height="{h}" fill="{BG}"/>{body}</svg>', encoding="utf-8")

def t(x,y,s,size=14,cls="",extra=""):
    return f'<text x="{x}" y="{y}" font-size="{size}" class="{cls}" {extra}>{e(str(s))}</text>'
def sq(x,y,s,fill,delay=None,op=1):
    a = f' class="p" style="animation-delay:{delay:.2f}s"' if delay is not None else ""
    return f'<rect x="{x:.1f}" y="{y:.1f}" width="{s}" height="{s}" rx="1" fill="{fill}" fill-opacity="{op:.2f}"{a}/>'
def title(label, cmd):
    return sq(24,20,11,RED)+t(44,31,label,17,"b")+t(54+len(label)*10.4,31,cmd,13,"m")
def icon(n,x,y,size,color):
    return f'<path transform="translate({x} {y}) scale({size/24})" fill="{color}" d="{ICONS[n]}"/>' if n in ICONS else ""

def get(url, data=None):
    h={"User-Agent":USER}
    tok=os.getenv("GITHUB_TOKEN")
    if tok and "api.github.com" in url: h["Authorization"]=f"Bearer {tok}"
    return urllib.request.urlopen(urllib.request.Request(url,data=data,headers=h),timeout=20).read()

# ── portrait en carrés : photo.jpg s'il existe, sinon l'avatar GitHub ──
def portrait(x0,y0,size,n=42):
    try:
        from PIL import Image, ImageOps
        local=ROOT/"photo.jpg"
        raw=local.read_bytes() if local.exists() else get(f"https://github.com/{USER}.png?size=200")
        im=ImageOps.fit(Image.open(io.BytesIO(raw)).convert("L"),(n,n))
        im=ImageOps.autocontrast(im,1); px=im.load()
        c=size/n; out=""
        for j in range(n):
            for i in range(n):
                v=px[i,j]/255; d=((i-n/2)**2+(j-n/2)**2)**.5/(n/2)
                if d>1 or v<.08: continue
                out+=sq(x0+i*c,y0+j*c,round(c-1,1),RED,random.random()*1.6,v)
        return out
    except Exception as ex:
        print("portrait : avatar indisponible, motif temporaire (",ex,")")
        c=size/22
        return "".join(sq(x0+i*c,y0+j*c,round(c-2,1),RED,random.random()*1.6,random.uniform(.15,.9))
            for j in range(22) for i in range(22) if (i-10.5)**2+(j-10.5)**2<=110)

FONT={"O":"01110 10001 10001 10001 10001 10001 01110","M":"10001 11011 10101 10101 10001 10001 10001",
 "A":"01110 10001 10001 11111 10001 10001 10001","R":"11110 10001 10001 11110 10100 10010 10001"}
def hero():
    b=portrait(30,30,240)
    c=17; x=305
    for ch in NAME:
        for j,row in enumerate(FONT[ch].split()):
            for i,v in enumerate(row):
                if v=="1": b+=sq(x+i*c,58+j*c,c-3,RED,.4+random.random()*1.4)
        x+=6*c
    a,_,z=TAGLINE.partition(", ")
    b+=t(305,213,a,15,"b")+t(305,234,z,14)+t(305,260,PLACE,12,"m")
    svg("hero",850,300,b)

def about():
    b=title("about","git log --graph")
    b+=f'<path d="M36 64V{64+32*(len(LOG)-1)}" stroke="{DIM}" stroke-width="3"/>'
    for k,(msg,date) in enumerate(LOG):
        y=64+32*k; h=f"{random.getrandbits(28):07x}"
        g=f'<g class="p" style="animation-delay:{k*.25}s"><circle cx="36" cy="{y}" r="6" fill="{BG if k==0 else RED}" stroke="{RED}" stroke-width="3"/>'
        g+=t(58,y+5,h,13,"r")
        x=128
        if k==0: g+=t(x,y+5,"(HEAD -> main)",13,"r b"); x+=120
        g+=t(x,y+5,msg,13)+t(826,y+5,date,12,"m",'text-anchor="end"')
        b+=g+"</g>"
    svg("about",850,250,b)

def stack():
    b=title("stack",f"ls ~/stack | wc -l   # {len(STACK)}")
    for k,(n,label) in enumerate(STACK):
        x=38+(k%8)*100; y=58+(k//8)*88
        b+=f'<g class="p" style="animation-delay:{k*.08:.2f}s">'+icon(n,x+18,y,36,INK if n=="nextdotjs" else RED)+t(x+36,y+57,label,12,"",'text-anchor="middle"')+"</g>"
    svg("stack",850,232,b)

# ── données GitHub réelles ──
def fetch():
    d={"repos":None,"stars":None,"followers":None,"langs":{},"days":None,"total":None}
    try:
        u=json.loads(get(f"https://api.github.com/users/{USER}"))
        d["repos"],d["followers"]=u["public_repos"],u["followers"]
        repos=json.loads(get(f"https://api.github.com/users/{USER}/repos?per_page=100&type=owner"))
        d["stars"]=sum(r["stargazers_count"] for r in repos)
        for r in [r for r in repos if not r["fork"]]:
            for lang,n in json.loads(get(r["languages_url"])).items():
                d["langs"][lang]=d["langs"].get(lang,0)+n
    except Exception as ex: print("API REST :",ex)
    if os.getenv("GITHUB_TOKEN"):
        try:
            q='query($u:String!){user(login:$u){contributionsCollection{contributionCalendar{totalContributions weeks{contributionDays{contributionCount}}}}}}'
            res=json.loads(get("https://api.github.com/graphql",json.dumps({"query":q,"variables":{"u":USER}}).encode()))
            cal=res["data"]["user"]["contributionsCollection"]["contributionCalendar"]
            d["total"]=cal["totalContributions"]
            d["days"]=[[x["contributionCount"] for x in w["contributionDays"]] for w in cal["weeks"]]
        except Exception as ex: print("GraphQL :",ex)
    return d

def stats(d):
    b=title("stats","gh api users/"+USER)
    items=[("contributions",d["total"]),("repos",d["repos"]),("stars",d["stars"]),("followers",d["followers"])]
    top=max([v for _,v in items[1:] if v] or [1])
    for k,(label,v) in enumerate(items):
        x=34+k*105
        n=8 if k==0 and v else (0 if not v else max(1,round(8*v/top)))
        b+="".join(sq(x+i*19,182-j*15,13,RED if j>n//2 else DIM,k*.15+j*.07) for j in range(n) for i in range(3))
        b+=t(x,197-n*15-12 if n else 170,"—" if v is None else v,20,"b")+t(x,218,label,11,"m")
    b+=sq(490,52,9,RED)+t(506,61,"languages",13,"b")
    tot=sum(d["langs"].values()); top5=sorted(d["langs"].items(),key=lambda a:-a[1])[:5]
    colors=[RED,"#c0152f",DIM,"#e9b9bf","#5a1a24"]
    cells=[]
    for i,(_,n) in enumerate(top5): cells+=[colors[i]]*round(100*n/tot)
    for k in range(100):
        b+=sq(490+(k%10)*16,76+(k//10)*14,11,cells[k] if k<len(cells) else DARK,k*.012)
    for i,(lang,n) in enumerate(top5):
        y=86+i*24
        b+=sq(668,y-9,9,colors[i])+t(684,y,lang[:12],12)+t(826,y,f"{100*n/tot:.0f}%",12,"m",'text-anchor="end"')
    svg("stats",850,236,b)

def streak(d):
    b=title("streak","last 12 months")
    days=d["days"]
    for w in range(53):
        for j in range(7):
            if days and (w>=len(days) or j>=len(days[w])): continue
            n=days[w][j] if days else 0
            fill=DARK if n==0 else (DIM if n<3 else "#c0152f" if n<7 else RED)
            b+=sq(28+w*12.5,52+j*13,10,fill,w*.025+j*.02)
    if days:
        flat=[n for w in days for n in w]
        best=run=0
        for n in flat: run=run+1 if n else 0; best=max(best,run)
        cur=0
        for n in reversed(flat if flat[-1] else flat[:-1]):
            if not n: break
            cur+=1
        vals=[(d["total"],"contributions"),(f"{cur} days","current streak"),(f"{best} days","longest streak")]
    else: vals=[("—","waiting for first run")]
    for i,(v,l) in enumerate(vals): b+=t(704,68+i*34,v,17,"b r")+t(704,82+i*34,l,10,"m")
    svg("streak",850,160,b)

def projects():
    for f,name,l1,l2,tech in PROJECTS:
        b=f'<rect x="1" y="1" width="418" height="148" fill="none" stroke="{DARK}" stroke-width="2"/>'
        b+=sq(20,22,11,RED)+t(40,33,name,16,"b r")+t(20,68,l1,12)+t(20,88,l2,12)+t(20,128,tech,11,"m")
        b+="".join(sq(330+i*11,22+j*11,8,RED,random.random()*1.5,random.uniform(.1,.7)) for i in range(7) for j in range(2))
        svg("project-"+f,420,150,b)

def footer():
    for n,label in LINKS:
        svg("link-"+n,205,56,icon(n,44,17,22,RED)+t(78,33,label,14,"b"))
    b=sq(24,24,10,RED)+t(44,34,"$ git push origin main",15,"b")+t(24,60,"Writing objects: 100%, done. Thanks for visiting.",13,"m")
    b+="".join(sq(24+i*13.4,76,10,RED,i*.04) for i in range(60))
    svg("footer",850,110,b)

if __name__=="__main__":
    d=fetch()
    hero(); about(); stack(); stats(d); streak(d); projects(); footer()
    print("OK : SVG générés dans assets/")
