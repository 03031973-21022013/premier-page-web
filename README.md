# premier-page-web
proposition prestation
import React from "react";
import { motion } from "framer-motion";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Badge } from "@/components/ui/badge";
import { Separator } from "@/components/ui/separator";
import { CheckCircle, Mail, Phone, MapPin, ArrowRight, Shield, Rocket, Star, Info } from "lucide-react";

const container = {
hidden: { opacity: 0, y: 20 },
show: { opacity: 1, y: 0, transition: { duration: 0.6 } },
};

const stagger = {
hidden: { opacity: 0, y: 20 },
show: (i = 1) => ({ opacity: 1, y: 0, transition: { delay: i \* 0.08, duration: 0.5 } }),
};

export default function FlorenceCECI() {
return ( <div className="min-h-screen bg-gradient-to-b from-white to-slate-50 text-slate-900">
{/\* Header \*/} <header className="sticky top-0 z-40 backdrop-blur supports-[backdrop-filter]:bg-white/60 bg-white/40 border-b"> <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-3 flex items-center justify-between"> <div className="flex items-center gap-3"> <div className="size-9 rounded-2xl bg-slate-900 text-white grid place-items-center shadow font-bold">FC</div> <span className="font-semibold tracking-tight">Florence CECI</span> </div> <nav className="hidden md:flex items-center gap-6 text-sm"> <a href="#services" className="hover:underline">Prestations</a> <a href="#apropos" className="hover:underline">À propos</a> <a href="#infos" className="hover:underline">Infos pratiques</a> <a href="#contact" className="hover:underline">Contact</a> </nav> <div className="flex items-center gap-2"> <Button asChild className="rounded-2xl"> <a href="#contact" className="inline-flex items-center gap-2">Prendre contact <ArrowRight className="size-4"/></a> </Button> </div> </div> </header>

```
  {/* Hero */}
  <section className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-20">
    <div className="grid lg:grid-cols-2 gap-10 items-center">
      <motion.div initial="hidden" animate="show" variants={container}>
        <Badge className="rounded-full px-3 py-1">Conseil • Expertise • Coordination & Intervention sociale</Badge>
        <h1 className="mt-4 text-4xl sm:text-5xl font-extrabold tracking-tight">
          Madame Florence Woulé Ébongué
          <span className="block text-slate-500 font-semibold">Assistante de Service Social DE (depuis 2003)</span>
        </h1>
        <p className="mt-5 text-slate-600 max-w-xl">
          Interventions temporaires et partielles en établissements sociaux et médico‑sociaux, accompagnement des publics variés, respect du code déontologique et du secret professionnel (C. pénal art. 226‑13/226‑14).
        </p>
        <div className="mt-6 flex flex-wrap gap-3">
          <Button size="lg" className="rounded-2xl" asChild>
            <a href="#services" className="inline-flex items-center gap-2">Découvrir les prestations</a>
          </Button>
          <Button variant="outline" size="lg" className="rounded-2xl" asChild>
            <a href="#contact">Demander une disponibilité</a>
          </Button>
        </div>
        <ul className="mt-6 grid sm:grid-cols-3 gap-3 text-sm text-slate-600">
          {["Interventions en milieu médico‑social", "Travail en équipe & coordination", "Protection des personnes vulnérables"].map((t, idx) => (
            <motion.li key={t} custom={idx} initial="hidden" animate="show" variants={stagger} className="flex items-center gap-2">
              <CheckCircle className="size-4"/> {t}
            </motion.li>
          ))}
        </ul>
      </motion.div>

      <motion.div initial={{ opacity: 0, scale: 0.98 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 0.6 }}>
        <div className="relative">
          <div className="absolute inset-0 bg-gradient-to-tr from-slate-200 to-transparent rounded-3xl blur-2xl"/>
          <div className="relative rounded-3xl overflow-hidden shadow-2xl border h-[420px] grid place-items-center">
            {/* Remplacer par l'URL de votre logo hébergé si souhaité */}
            <div className="text-center p-6">
              <div className="text-2xl font-bold">Florence CECI</div>
              <div className="text-slate-500 text-sm mt-1">Conseil • Expertise • Coordination • Intervention sociale</div>
            </div>
          </div>
        </div>
      </motion.div>
    </div>
  </section>

  <Separator className="max-w-7xl mx-auto" />

  {/* Prestations */}
  <section id="services" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16">
    <motion.h2 initial="hidden" animate="show" variants={container} className="text-3xl font-bold tracking-tight">Prestations</motion.h2>
    <p className="mt-2 text-slate-600 max-w-3xl">
      Intervention en établissements sociaux, médico‑sociaux ou en entreprise (EHPAD, FJT, FTM, résidences autonomie, associations…).
    </p>

    <div className="mt-8 grid gap-6 md:grid-cols-2 xl:grid-cols-2">
      {/* Intervention d'action sociale */}
      <motion.div custom={0} initial="hidden" animate="show" variants={stagger}>
        <Card className="rounded-2xl shadow-sm h-full border-slate-200">
          <CardHeader className="flex-row items-center justify-between">
            <CardTitle className="flex items-center gap-2">
              <Shield className="size-5"/> Intervention d’action sociale
            </CardTitle>
            <Badge variant="secondary" className="rounded-full">Sur mission</Badge>
          </CardHeader>
          <CardContent>
            <ul className="space-y-2 text-slate-600">
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Accompagnement des résidents : tri administratif, gestion & suivi budgétaire, déclarations d’impôts, accès aux droits.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Soutien aux personnes isolées et aux familles (fin de vie, démarches après décès).</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Actions collectives d’information, accès aux soins, préparation des sorties d’hospitalisation.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Signalements et coordination pour mesures de protection juridique (tutelle, curatelle…).</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Permanences sociales pour les collaborateurs (lien direction/RH/santé au travail/CE).</li>
            </ul>
          </CardContent>
        </Card>
      </motion.div>

      {/* Expertise & Conseil */}
      <motion.div custom={1} initial="hidden" animate="show" variants={stagger}>
        <Card className="rounded-2xl shadow-sm h-full border-slate-200">
          <CardHeader className="flex-row items-center justify-between">
            <CardTitle className="flex items-center gap-2">
              <Rocket className="size-5"/> Expertise & Conseil
            </CardTitle>
            <Badge variant="secondary" className="rounded-full">Sur devis</Badge>
          </CardHeader>
          <CardContent>
            <ul className="space-y-2 text-slate-600">
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Diagnostic & structuration de service social en ESMS.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Méthodologie, outils et priorisation de l’intervention sociale pour fluidifier les parcours patients.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Travail partenarial interne/externe pour des sorties d’hospitalisation complexes.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Médiation établissement/familles et recherche de solutions adaptées.</li>
            </ul>
          </CardContent>
        </Card>
      </motion.div>
    </div>
  </section>

  {/* À propos */}
  <section id="apropos" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16">
    <div className="grid lg:grid-cols-2 gap-10 items-center">
      <motion.div initial="hidden" animate="show" variants={container}>
        <h2 className="text-3xl font-bold tracking-tight">À propos</h2>
        <p className="mt-4 text-slate-600">
          Forte de vingt ans d’expérience, Assistante de Service Social diplômée d’État (2003), j’interviens auprès de publics variés en respectant le code déontologique et le secret professionnel. Le travail en équipe, le partage d’informations utiles à l’analyse globale et la protection des personnes vulnérables guident mes interventions.
        </p>
        <div className="mt-6 grid sm:grid-cols-3 gap-4">
          {[{n:"20+ ans", t:"d’expérience"},{n:"Multi‑publics", t:"sanitaire & médico‑social"},{n:"Délais", t:"interventions souples"}].map((kpi) => (
            <Card key={kpi.t} className="rounded-2xl">
              <CardContent className="p-6">
                <div className="text-2xl font-bold">{kpi.n}</div>
                <div className="text-sm text-slate-600">{kpi.t}</div>
              </CardContent>
            </Card>
          ))}
        </div>
      </motion.div>
      <motion.div initial={{ opacity: 0, x: 20 }} whileInView={{ opacity: 1, x: 0 }} viewport={{ once: true }} transition={{ duration: 0.6 }}>
        <Card className="rounded-2xl">
          <CardHeader>
            <CardTitle>Engagements</CardTitle>
          </CardHeader>
          <CardContent>
            <ul className="space-y-3 text-slate-600">
              <li className="flex items-start gap-2"><Shield className="size-4 mt-0.5"/> Déontologie & confidentialité (C. pénal 226‑13/226‑14)</li>
              <li className="flex items-start gap-2"><Star className="size-4 mt-0.5"/> Coopération pluridisciplinaire & communication transparente</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Accompagnement centré sur l’intérêt de la personne et de l’institution</li>
            </ul>
          </CardContent>
        </Card>
      </motion.div>
    </div>
  </section>

  {/* Informations pratiques */}
  <section id="infos" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16">
    <h2 className="text-3xl font-bold tracking-tight">Informations pratiques</h2>
    <div className="mt-6 grid md:grid-cols-2 gap-6">
      <Card className="rounded-2xl">
        <CardHeader>
          <CardTitle className="flex items-center gap-2"><Info className="size-5"/> Disponibilités</CardTitle>
        </CardHeader>
        <CardContent className="text-slate-600">
          Jusqu’à 3 jours par semaine pour l’instant.
        </CardContent>
      </Card>
      <Card className="rounded-2xl">
        <CardHeader>
          <CardTitle className="flex items-center gap-2"><Info className="size-5"/> Besoins logistiques</CardTitle>
        </CardHeader>
        <CardContent className="text-slate-600">
          Bureau individuel avec internet, micro‑ordinateur, imprimante, scanner et téléphone (si possible).
        </CardContent>
      </Card>
    </div>
  </section>

  {/* Contact */}
  <section id="contact" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16">
    <div className="grid lg:grid-cols-2 gap-10">
      <div>
        <h2 className="text-3xl font-bold tracking-tight">Contact</h2>
        <p className="mt-2 text-slate-600">Réponse rapide par e‑mail ou téléphone.</p>

        <div className="mt-6 space-y-3 text-slate-600 text-sm">
          <div className="flex items-center gap-2"><Mail className="size-4"/> ebongueflorence@gmail.com</div>
          <div className="flex items-center gap-2"><Phone className="size-4"/> 06 87 85 74 07</div>
          <div className="flex items-center gap-2"><MapPin className="size-4"/> Île‑de‑France</div>
        </div>
      </div>

      <Card className="rounded-2xl">
        <CardContent className="p-6">
          <form onSubmit={(e) => e.preventDefault()} className="grid gap-4">
            <div>
              <label className="text-sm text-slate-600">Nom</label>
              <Input placeholder="Votre nom" className="mt-1" required />
            </div>
            <div>
              <label className="text-sm text-slate-600">E‑mail</label>
              <Input type="email" placeholder="vous@exemple.fr" className="mt-1" required />
            </div>
            <div>
              <label className="text-sm text-slate-600">Message</label>
              <Textarea placeholder="Décrivez votre besoin" className="mt-1" rows={5} required />
            </div>
            <Button type="submit" className="rounded-2xl">Envoyer la demande</Button>
          </form>
        </CardContent>
      </Card>
    </div>
  </section>

  {/* Footer */}
  <footer className="border-t">
    <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-10 text-sm text-slate-500">
      <div className="flex flex-col md:flex-row items-center justify-between gap-4">
        <p>© {new Date().getFullYear()} Florence CECI — SIRET 883 516 718 00011</p>
        <div className="flex items-center gap-4">
          <a href="#" className="hover:underline">Mentions légales</a>
          <a href="#" className="hover:underline">Politique de confidentialité</a>
        </div>
      </div>
    </div>
  </footer>
</div>
```

);
}

import React from "react";
import { motion } from "framer-motion";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Badge } from "@/components/ui/badge";
import { Separator } from "@/components/ui/separator";
import { CheckCircle, Mail, Phone, MapPin, ArrowRight, Shield, Rocket, Star, Info } from "lucide-react";

const container = {
hidden: { opacity: 0, y: 20 },
show: { opacity: 1, y: 0, transition: { duration: 0.6 } },
};

const stagger = {
hidden: { opacity: 0, y: 20 },
show: (i = 1) => ({ opacity: 1, y: 0, transition: { delay: i \* 0.08, duration: 0.5 } }),
};

export default function FlorenceCECI() {
return ( <div className="min-h-screen bg-gradient-to-b from-white to-slate-50 text-slate-900">
{/\* Header \*/} <header className="sticky top-0 z-40 backdrop-blur supports-[backdrop-filter]:bg-white/60 bg-white/40 border-b"> <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-3 flex items-center justify-between"> <div className="flex items-center gap-3"> <div className="size-9 rounded-2xl bg-slate-900 text-white grid place-items-center shadow font-bold">FC</div> <span className="font-semibold tracking-tight">Florence CECI</span> </div> <nav className="hidden md:flex items-center gap-6 text-sm"> <a href="#services" className="hover:underline">Prestations</a> <a href="#apropos" className="hover:underline">À propos</a> <a href="#infos" className="hover:underline">Infos pratiques</a> <a href="#contact" className="hover:underline">Contact</a> </nav> <div className="flex items-center gap-2"> <Button asChild className="rounded-2xl"> <a href="#contact" className="inline-flex items-center gap-2">Prendre contact <ArrowRight className="size-4"/></a> </Button> </div> </div> </header>

```
  {/* Hero */}
  <section className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-20">
    <div className="grid lg:grid-cols-2 gap-10 items-center">
      <motion.div initial="hidden" animate="show" variants={container}>
        <Badge className="rounded-full px-3 py-1">Conseil • Expertise • Coordination & Intervention sociale</Badge>
        <h1 className="mt-4 text-4xl sm:text-5xl font-extrabold tracking-tight">
          Madame Florence Woulé Ébongué
          <span className="block text-slate-500 font-semibold">Assistante de Service Social DE (depuis 2003)</span>
        </h1>
        <p className="mt-5 text-slate-600 max-w-xl">
          Interventions temporaires et partielles en établissements sociaux et médico‑sociaux, accompagnement des publics variés, respect du code déontologique et du secret professionnel (C. pénal art. 226‑13/226‑14).
        </p>
        <div className="mt-6 flex flex-wrap gap-3">
          <Button size="lg" className="rounded-2xl" asChild>
            <a href="#services" className="inline-flex items-center gap-2">Découvrir les prestations</a>
          </Button>
          <Button variant="outline" size="lg" className="rounded-2xl" asChild>
            <a href="#contact">Demander une disponibilité</a>
          </Button>
        </div>
        <ul className="mt-6 grid sm:grid-cols-3 gap-3 text-sm text-slate-600">
          {["Interventions en milieu médico‑social", "Travail en équipe & coordination", "Protection des personnes vulnérables"].map((t, idx) => (
            <motion.li key={t} custom={idx} initial="hidden" animate="show" variants={stagger} className="flex items-center gap-2">
              <CheckCircle className="size-4"/> {t}
            </motion.li>
          ))}
        </ul>
      </motion.div>

      <motion.div initial={{ opacity: 0, scale: 0.98 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 0.6 }}>
        <div className="relative">
          <div className="absolute inset-0 bg-gradient-to-tr from-slate-200 to-transparent rounded-3xl blur-2xl"/>
          <div className="relative rounded-3xl overflow-hidden shadow-2xl border h-[420px] grid place-items-center">
            {/* Remplacer par l'URL de votre logo hébergé si souhaité */}
            <div className="text-center p-6">
              <div className="text-2xl font-bold">Florence CECI</div>
              <div className="text-slate-500 text-sm mt-1">Conseil • Expertise • Coordination • Intervention sociale</div>
            </div>
          </div>
        </div>
      </motion.div>
    </div>
  </section>

  <Separator className="max-w-7xl mx-auto" />

  {/* Prestations */}
  <section id="services" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16">
    <motion.h2 initial="hidden" animate="show" variants={container} className="text-3xl font-bold tracking-tight">Prestations</motion.h2>
    <p className="mt-2 text-slate-600 max-w-3xl">
      Intervention en établissements sociaux, médico‑sociaux ou en entreprise (EHPAD, FJT, FTM, résidences autonomie, associations…).
    </p>

    <div className="mt-8 grid gap-6 md:grid-cols-2 xl:grid-cols-2">
      {/* Intervention d'action sociale */}
      <motion.div custom={0} initial="hidden" animate="show" variants={stagger}>
        <Card className="rounded-2xl shadow-sm h-full border-slate-200">
          <CardHeader className="flex-row items-center justify-between">
            <CardTitle className="flex items-center gap-2">
              <Shield className="size-5"/> Intervention d’action sociale
            </CardTitle>
            <Badge variant="secondary" className="rounded-full">Sur mission</Badge>
          </CardHeader>
          <CardContent>
            <ul className="space-y-2 text-slate-600">
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Accompagnement des résidents : tri administratif, gestion & suivi budgétaire, déclarations d’impôts, accès aux droits.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Soutien aux personnes isolées et aux familles (fin de vie, démarches après décès).</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Actions collectives d’information, accès aux soins, préparation des sorties d’hospitalisation.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Signalements et coordination pour mesures de protection juridique (tutelle, curatelle…).</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Permanences sociales pour les collaborateurs (lien direction/RH/santé au travail/CE).</li>
            </ul>
          </CardContent>
        </Card>
      </motion.div>

      {/* Expertise & Conseil */}
      <motion.div custom={1} initial="hidden" animate="show" variants={stagger}>
        <Card className="rounded-2xl shadow-sm h-full border-slate-200">
          <CardHeader className="flex-row items-center justify-between">
            <CardTitle className="flex items-center gap-2">
              <Rocket className="size-5"/> Expertise & Conseil
            </CardTitle>
            <Badge variant="secondary" className="rounded-full">Sur devis</Badge>
          </CardHeader>
          <CardContent>
            <ul className="space-y-2 text-slate-600">
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Diagnostic & structuration de service social en ESMS.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Méthodologie, outils et priorisation de l’intervention sociale pour fluidifier les parcours patients.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Travail partenarial interne/externe pour des sorties d’hospitalisation complexes.</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Médiation établissement/familles et recherche de solutions adaptées.</li>
            </ul>
          </CardContent>
        </Card>
      </motion.div>
    </div>
  </section>

  {/* À propos */}
  <section id="apropos" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16">
    <div className="grid lg:grid-cols-2 gap-10 items-center">
      <motion.div initial="hidden" animate="show" variants={container}>
        <h2 className="text-3xl font-bold tracking-tight">À propos</h2>
        <p className="mt-4 text-slate-600">
          Forte de vingt ans d’expérience, Assistante de Service Social diplômée d’État (2003), j’interviens auprès de publics variés en respectant le code déontologique et le secret professionnel. Le travail en équipe, le partage d’informations utiles à l’analyse globale et la protection des personnes vulnérables guident mes interventions.
        </p>
        <div className="mt-6 grid sm:grid-cols-3 gap-4">
          {[{n:"20+ ans", t:"d’expérience"},{n:"Multi‑publics", t:"sanitaire & médico‑social"},{n:"Délais", t:"interventions souples"}].map((kpi) => (
            <Card key={kpi.t} className="rounded-2xl">
              <CardContent className="p-6">
                <div className="text-2xl font-bold">{kpi.n}</div>
                <div className="text-sm text-slate-600">{kpi.t}</div>
              </CardContent>
            </Card>
          ))}
        </div>
      </motion.div>
      <motion.div initial={{ opacity: 0, x: 20 }} whileInView={{ opacity: 1, x: 0 }} viewport={{ once: true }} transition={{ duration: 0.6 }}>
        <Card className="rounded-2xl">
          <CardHeader>
            <CardTitle>Engagements</CardTitle>
          </CardHeader>
          <CardContent>
            <ul className="space-y-3 text-slate-600">
              <li className="flex items-start gap-2"><Shield className="size-4 mt-0.5"/> Déontologie & confidentialité (C. pénal 226‑13/226‑14)</li>
              <li className="flex items-start gap-2"><Star className="size-4 mt-0.5"/> Coopération pluridisciplinaire & communication transparente</li>
              <li className="flex items-start gap-2"><CheckCircle className="size-4 mt-0.5"/> Accompagnement centré sur l’intérêt de la personne et de l’institution</li>
            </ul>
          </CardContent>
        </Card>
      </motion.div>
    </div>
  </section>

  {/* Informations pratiques */}
  <section id="infos" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16">
    <h2 className="text-3xl font-bold tracking-tight">Informations pratiques</h2>
    <div className="mt-6 grid md:grid-cols-2 gap-6">
      <Card className="rounded-2xl">
        <CardHeader>
          <CardTitle className="flex items-center gap-2"><Info className="size-5"/> Disponibilités</CardTitle>
        </CardHeader>
        <CardContent className="text-slate-600">
          Jusqu’à 3 jours par semaine pour l’instant.
        </CardContent>
      </Card>
      <Card className="rounded-2xl">
        <CardHeader>
          <CardTitle className="flex items-center gap-2"><Info className="size-5"/> Besoins logistiques</CardTitle>
        </CardHeader>
        <CardContent className="text-slate-600">
          Bureau individuel avec internet, micro‑ordinateur, imprimante, scanner et téléphone (si possible).
        </CardContent>
      </Card>
    </div>
  </section>

  {/* Contact */}
  <section id="contact" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16">
    <div className="grid lg:grid-cols-2 gap-10">
      <div>
        <h2 className="text-3xl font-bold tracking-tight">Contact</h2>
        <p className="mt-2 text-slate-600">Réponse rapide par e‑mail ou téléphone.</p>

        <div className="mt-6 space-y-3 text-slate-600 text-sm">
          <div className="flex items-center gap-2"><Mail className="size-4"/> ebongueflorence@gmail.com</div>
          <div className="flex items-center gap-2"><Phone className="size-4"/> 06 87 85 74 07</div>
          <div className="flex items-center gap-2"><MapPin className="size-4"/> Île‑de‑France</div>
        </div>
      </div>

      <Card className="rounded-2xl">
        <CardContent className="p-6">
          <form onSubmit={(e) => e.preventDefault()} className="grid gap-4">
            <div>
              <label className="text-sm text-slate-600">Nom</label>
              <Input placeholder="Votre nom" className="mt-1" required />
            </div>
            <div>
              <label className="text-sm text-slate-600">E‑mail</label>
              <Input type="email" placeholder="vous@exemple.fr" className="mt-1" required />
            </div>
            <div>
              <label className="text-sm text-slate-600">Message</label>
              <Textarea placeholder="Décrivez votre besoin" className="mt-1" rows={5} required />
            </div>
            <Button type="submit" className="rounded-2xl">Envoyer la demande</Button>
          </form>
        </CardContent>
      </Card>
    </div>
  </section>

  {/* Footer */}
  <footer className="border-t">
    <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-10 text-sm text-slate-500">
      <div className="flex flex-col md:flex-row items-center justify-between gap-4">
        <p>© {new Date().getFullYear()} Florence CECI — SIRET 883 516 718 00011</p>
        <div className="flex items-center gap-4">
          <a href="#" className="hover:underline">Mentions légales</a>
          <a href="#" className="hover:underline">Politique de confidentialité</a>
        </div>
      </div>
    </div>
  </footer>
</div>
```

);
}
