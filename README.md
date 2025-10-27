# lesfootsfurieux-afk.github.io
import React, { useState, useEffect } from "react";
import { Coffee, MapPin, Heart, Clock, Award, Sparkles } from "lucide-react";
import { motion } from "framer-motion";
import { Card, CardContent } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";

const coffeeTypes = [
  {
    name: "Espresso",
    origin: "Italie",
    description: "Court, intense et corsé, l'espresso est la base de tous les cafés italiens.",
    image: "https://images.unsplash.com/photo-1510591509098-f4fdc6d0ff04?w=800&q=80",
    intensity: 5,
    tags: ["Intense", "Pur"]
  },
  {
    name: "Cappuccino",
    origin: "Italie",
    description: "Un mélange parfait d'espresso, de lait chaud et de mousse onctueuse.",
    image: "https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=800&q=80",
    intensity: 3,
    tags: ["Crémeux", "Équilibré"]
  },
  {
    name: "Latte",
    origin: "Italie",
    description: "Doux et lacté, le latte est parfait pour ceux qui préfèrent une expérience plus douce.",
    image: "https://images.unsplash.com/photo-1561882468-9110e03e0f78?w=800&q=80",
    intensity: 2,
    tags: ["Doux", "Lacté"]
  },
  {
    name: "Flat White",
    origin: "Australie",
    description: "Un espresso double avec du lait micro-moussé pour une texture veloutée.",
    image: "https://images.unsplash.com/photo-1634993780918-139a0bc00f0c?w=800&q=80",
    intensity: 4,
    tags: ["Velouté", "Moderne"]
  },
  {
    name: "Cold Brew",
    origin: "Japon",
    description: "Infusé à froid pendant 12-24h pour une douceur naturelle sans acidité.",
    image: "https://images.unsplash.com/photo-1517487881594-2787fef5ebf7?w=800&q=80",
    intensity: 3,
    tags: ["Froid", "Doux"]
  },
  {
    name: "Turkish Coffee",
    origin: "Turquie",
    description: "Café traditionnel moulu très fin, bouilli et servi avec son marc.",
    image: "https://images.unsplash.com/photo-1610889556528-9a770e32642f?w=800&q=80",
    intensity: 5,
    tags: ["Traditionnel", "Fort"]
  }
];

export default function Home() {
  const [scrollY, setScrollY] = useState(0);
  const [selectedCoffee, setSelectedCoffee] = useState(null);

  useEffect(() => {
    const handleScroll = () => setScrollY(window.scrollY);
    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  }, []);

  return (
    <div className="min-h-screen bg-[#FAFAF9]">
      {/* Hero Section */}
      <section className="relative h-screen flex items-center justify-center overflow-hidden bg-gradient-to-br from-amber-900 via-amber-800 to-orange-900">
        <div 
          className="absolute inset-0 opacity-20"
          style={{
            backgroundImage: "url('https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=1600&q=80')",
            backgroundSize: "cover",
            backgroundPosition: "center",
            transform: `translateY(${scrollY * 0.5}px)`
          }}
        />
        <div className="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-black/40" />
        
        <motion.div 
          initial={{ opacity: 0, y: 30 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1, ease: "easeOut" }}
          className="relative z-10 text-center px-6 max-w-4xl"
        >
          <motion.div
            initial={{ scale: 0 }}
            animate={{ scale: 1 }}
            transition={{ delay: 0.3, type: "spring" }}
            className="inline-flex items-center gap-2 bg-white/10 backdrop-blur-md px-6 py-3 rounded-full mb-8 border border-white/20"
          >
            <Sparkles className="w-5 h-5 text-amber-300" />
            <span className="text-amber-100 font-medium">Découvrez l'univers du café</span>
          </motion.div>
          
          <h1 className="text-6xl md:text-8xl font-bold text-white mb-6 tracking-tight">
            L'Art du Café
          </h1>
          <p className="text-xl md:text-2xl text-amber-100 mb-12 font-light leading-relaxed">
            Explorez les saveurs authentiques des cafés du monde entier
          </p>
          
          <Button 
            size="lg" 
            className="bg-amber-600 hover:bg-amber-700 text-white px-8 py-6 text-lg rounded-full shadow-2xl hover:shadow-amber-600/50 transition-all duration-300"
            onClick={() => window.scrollTo({ top: window.innerHeight, behavior: 'smooth' })}
          >
            <Coffee className="w-5 h-5 mr-2" />
            Explorer
          </Button>
        </motion.div>

        <div className="absolute bottom-8 left-1/2 transform -translate-x-1/2 animate-bounce">
          <div className="w-6 h-10 border-2 border-white/50 rounded-full flex justify-center">
            <div className="w-1 h-3 bg-white/70 rounded-full mt-2 animate-pulse" />
          </div>
        </div>
      </section>

      {/* Stats Section */}
      <section className="py-20 bg-white">
        <div className="max-w-7xl mx-auto px-6">
          <div className="grid grid-cols-2 md:grid-cols-4 gap-8">
            {[
              { icon: Coffee, label: "Types de café", value: "6+" },
              { icon: MapPin, label: "Pays d'origine", value: "5" },
              { icon: Heart, label: "Amateurs", value: "2.25M" },
              { icon: Award, label: "Années d'histoire", value: "500+" }
            ].map((stat, index) => (
              <motion.div
                key={stat.label}
                initial={{ opacity: 0, y: 20 }}
                whileInView={{ opacity: 1, y: 0 }}
                transition={{ delay: index * 0.1 }}
                viewport={{ once: true }}
                className="text-center"
              >
                <stat.icon className="w-8 h-8 text-amber-700 mx-auto mb-3" />
                <div className="text-4xl font-bold text-amber-900 mb-2">{stat.value}</div>
                <div className="text-gray-600 text-sm">{stat.label}</div>
              </motion.div>
            ))}
          </div>
        </div>
      </section>

      {/* Coffee Collection */}
      <section className="py-24 bg-gradient-to-b from-white to-amber-50">
        <div className="max-w-7xl mx-auto px-6">
          <motion.div
            initial={{ opacity: 0, y: 20 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            className="text-center mb-16"
          >
            <h2 className="text-5xl md:text-6xl font-bold text-amber-950 mb-4">
              Notre Collection
            </h2>
            <p className="text-xl text-gray-600 max-w-2xl mx-auto">
              Des classiques intemporels aux créations modernes, découvrez les saveurs qui font vibrer le monde
            </p>
          </motion.div>

          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            {coffeeTypes.map((coffee, index) => (
              <motion.div
                key={coffee.name}
                initial={{ opacity: 0, y: 30 }}
                whileInView={{ opacity: 1, y: 0 }}
                transition={{ delay: index * 0.1 }}
                viewport={{ once: true }}
                whileHover={{ y: -8 }}
              >
                <Card className="overflow-hidden bg-white border-0 shadow-lg hover:shadow-2xl transition-all duration-300 cursor-pointer group"
                  onClick={() => setSelectedCoffee(coffee)}
                >
                  <div className="relative h-72 overflow-hidden">
                    <img 
                      src={coffee.image} 
                      alt={coffee.name}
                      className="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
                    />
                    <div className="absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-transparent" />
                    
                    <div className="absolute top-4 right-4 flex gap-2">
                      {Array.from({ length: coffee.intensity }).map((_, i) => (
                        <div key={i} className="w-2 h-2 bg-amber-400 rounded-full shadow-lg" />
                      ))}
                    </div>

                    <div className="absolute bottom-4 left-4 right-4">
                      <h3 className="text-3xl font-bold text-white mb-2">{coffee.name}</h3>
                      <div className="flex items-center gap-2 text-amber-200">
                        <MapPin className="w-4 h-4" />
                        <span className="text-sm">{coffee.origin}</span>
                      </div>
                    </div>
                  </div>
                  
                  <CardContent className="p-6">
                    <p className="text-gray-600 mb-4 leading-relaxed">{coffee.description}</p>
                    <div className="flex gap-2 flex-wrap">
                      {coffee.tags.map(tag => (
                        <Badge key={tag} variant="secondary" className="bg-amber-100 text-amber-800 border-0">
                          {tag}
                        </Badge>
                      ))}
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </div>
        </div>
      </section>

      {/* History Section */}
      <section className="py-24 bg-amber-900 text-white relative overflow-hidden">
        <div className="absolute inset-0 opacity-10"
          style={{
            backgroundImage: "url('https://images.unsplash.com/photo-1447933601403-0c6688de566e?w=1600&q=80')",
            backgroundSize: "cover",
            backgroundPosition: "center"
          }}
        />
        <div className="relative z-10 max-w-4xl mx-auto px-6 text-center">
          <motion.div
            initial={{ opacity: 0, y: 20 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
          >
            <Clock className="w-16 h-16 mx-auto mb-6 text-amber-300" />
            <h2 className="text-4xl md:text-5xl font-bold mb-6">Une Histoire Millénaire</h2>
            <p className="text-xl text-amber-100 leading-relaxed mb-8">
              Du 9ème siècle en Éthiopie aux cafés parisiens du 17ème siècle, le café a voyagé à travers les continents, 
              transformant les cultures et devenant la deuxième boisson la plus consommée au monde après l'eau.
            </p>
            <p className="text-lg text-amber-200 leading-relaxed">
              Aujourd'hui, plus de 2,25 milliards de tasses sont savourées chaque jour, 
              faisant du café bien plus qu'une simple boisson - un rituel universel qui rassemble les gens.
            </p>
          </motion.div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-amber-950 text-amber-200 py-12">
        <div className="max-w-7xl mx-auto px-6 text-center">
          <Coffee className="w-12 h-12 mx-auto mb-4 text-amber-500" />
          <p className="text-lg mb-2">L'Art du Café</p>
          <p className="text-sm text-amber-400">Savourez chaque instant ☕</p>
        </div>
      </footer>
    </div>
  );
}
