# Velocita---sneakers-
{
  "name": "velocita-sneakers",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "14.1.0",
    "react": "^18",
    "react-dom": "^18",
    "mongoose": "^8.1.1",
    "next-auth": "^4.24.5",
    "framer-motion": "^11.0.3",
    "lucide-react": "^0.323.0",
    "stripe": "^14.16.0",
    "razorpay": "^2.9.2",
    "zustand": "^4.5.0",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.2.1"
  },
  "devDependencies": {
    "typescript": "^5",
    "@types/node": "^20",
    "@types/react": "^18",
    "@types/react-dom": "^18",
    "postcss": "^8",
    "tailwindcss": "^3.4.1"
  }
}
import mongoose from 'mongoose';

const MONGODB_URI = process.env.MONGODB_URI;

if (!MONGODB_URI) {
  throw new Error('Please define the MONGODB_URI environment variable');
}

export const dbConnect = async () => {
  if (mongoose.connection.readyState >= 1) return;
  return mongoose.connect(MONGODB_URI);
};
import React from 'react';
import { motion } from 'framer-motion';
import { ShoppingCart, ArrowRight } from 'lucide-react';

export default function HomePage() {
  return (
    <main className="bg-black text-white min-h-screen">
      {/* Hero Section */}
      <section className="h-screen flex flex-col justify-center items-center text-center px-6">
        <h1 className="text-8xl font-black italic tracking-tighter mb-4">
          VELOCITÀ
        </h1>
        <p className="text-gray-400 text-xl tracking-widest uppercase mb-8">
          The Pinnacle of Modern Footwear
        </p>
        <button className="bg-white text-black px-12 py-4 font-bold rounded-full hover:bg-blue-600 hover:text-white transition-all flex items-center gap-2">
          SHOP COLLECTION <ArrowRight size={20} />
        </button>
      </section>

      {/* Featured Products Grid */}
      <section className="py-20 container mx-auto px-6">
        <h2 className="text-3xl font-bold mb-12 uppercase tracking-widest">New Arrivals</h2>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-10">
          {[1, 2, 3].map((item) => (
            <div key={item} className="group cursor-pointer">
              <div className="bg-[#111] aspect-square rounded-2xl overflow-hidden border border-white/10 relative">
                <div className="absolute top-4 right-4 z-10">
                   <ShoppingCart className="text-white hover:text-blue-500" />
                </div>
                <div className="w-full h-full bg-gradient-to-br from-blue-900/20 to-transparent" />
              </div>
              <h3 className="mt-4 text-xl font-bold">Genesis Midnight X-{item}</h3>
              <p className="text-gray-500">$299.00</p>
            </div>
          ))}
        </div>
      </section>
    </main>
  );
}
import { NextResponse } from 'next/server';
import { dbConnect } from '@/lib/db';
import mongoose from 'mongoose';

const ProductSchema = new mongoose.Schema({
  name: String,
  price: Number,
  image: String,
  category: String,
});

const Product = mongoose.models.Product || mongoose.model('Product', ProductSchema);

export async function GET() {
  await dbConnect();
  const products = await Product.find({});
  return NextResponse.json(products);
}
