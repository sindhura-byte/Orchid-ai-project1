# Orchid ai mini project 

  
        <of transaction and withdrawal and also deposit the amount using the network only



storage.ts
+115
// Local storage utility for offline UPI data persistence

export interface UserProfile {
  name: string;
  phone: string;
  upiId: string;
  pin: string;
  balance: number;
}

export interface Transaction {
  id: string;
  type: "send" | "receive" | "deposit" | "withdraw";
  amount: number;
  from: string;
  to: string;
  timestamp: number;
  note: string;
  status: "success" | "failed" | "pending";
}

export interface Contact {
  name: string;
  phone: string;
  upiId: string;
}

const KEYS = {
  profile: "upi_profile",
  transactions: "upi_transactions",
  contacts: "upi_contacts",
  isSetup: "upi_is_setup",
};

function get<T>(key: string, fallback: T): T {
  if (typeof window === "undefined") return fallback;
  try {
    const val = localStorage.getItem(key);
    return val ? JSON.parse(val) : fallback;
  } catch {
    return fallback;
  }
}

function set(key: string, value: unknown) {
  if (typeof window === "undefined") return;
  localStorage.setItem(key, JSON.stringify(value));
}

// Profile
export function getProfile(): UserProfile | null {
  return get<UserProfile | null>(KEYS.profile, null);
}

export function setProfile(profile: UserProfile) {
  set(KEYS.profile, profile);
}

export function isSetup(): boolean {
  return get<boolean>(KEYS.isSetup, false);
}

export function markSetup() {
  set(KEYS.isSetup, true);
}

// Transactions
export function getTransactions(): Transaction[] {
  return get<Transaction[]>(KEYS.transactions, []);
}

export function addTransaction(tx: Transaction) {
  const txs = getTransactions();
  txs.unshift(tx);
  set(KEYS.transactions, txs);
}

// Contacts
export function getContacts(): Contact[] {
  return get<Contact[]>(KEYS.contacts, DEFAULT_CONTACTS);
}

export function addContact(contact: Contact) {
  const contacts = getContacts();
  if (!contacts.find((c) => c.phone === contact.phone)) {
    contacts.push(contact);
    set(KEYS.contacts, contacts);
  }
}

// Generate transaction ID
export function generateTxId(): string {
  return "TXN" + Date.now().toString(36).toUpperCase() + Math.random().toString(36).substring(2, 6).toUpperCase();
}

// Default contacts for demo
const DEFAULT_CONTACTS: Contact[] = [
  { name: "Rahul Kumar", phone: "9876543210", upiId: "rahul@upi" },
  { name: "Priya Sharma", phone: "9876543211", upiId: "priya@upi" },
  { name: "Amit Patel", phone: "9876543212", upiId: "amit@upi" },
  { name: "Sneha Gupta", phone: "9876543213", upiId: "sneha@upi" },
  { name: "Vikram Singh", phone: "9876543214", upiId: "vikram@upi" },
  { name: "Neha Reddy", phone: "9876543215", upiId: "neha@upi" },
];

// Default profile for first-time setup
export function createDefaultProfile(name: string, phone: string): UserProfile {
  return {
    name,
    phone,
    upiId: `${phone}@upi`,
    pin: "1234",
    balance: 25000,
  };
}
Updated todos
upi-context.tsx
+166
"use client";

import React, { createContext, useContext, useState, useEffect, useCallback } from "react";
import {
  UserProfile,
  Transaction,
  Contact,
  getProfile,
  setProfile as saveProfile,
  getTransactions,
  addTransaction as saveTransaction,
  getContacts,
  addContact as saveContact,
  isSetup,
  markSetup,
  createDefaultProfile,
  generateTxId,
} from "@/lib/storage";

interface UpiContextType {
  profile: UserProfile | null;
  transactions: Transaction[];
  contacts: Contact[];
  setupDone: boolean;
  setupAccount: (name: string, phone: string) => void;
  sendMoney: (to: Contact, amount: number, pin: string, note: string) => { success: boolean; message: string };
  deposit: (amount: number, pin: string) => { success: boolean; message: string };
  withdraw: (amount: number, pin: string) => { success: boolean; message: string };
  changePin: (oldPin: string, newPin: string) => { success: boolean; message: string };
  refreshData: () => void;
}

const UpiContext = createContext<UpiContextType | null>(null);

export function useUpi() {
  const ctx = useContext(UpiContext);
  if (!ctx) throw new Error("useUpi must be used within UpiProvider");
  return ctx;
}

export function UpiProvider({ children }: { children: React.ReactNode }) {
  const [profile, setProfileState] = useState<UserProfile | null>(null);
  const [transactions, setTransactions] = useState<Transaction[]>([]);
  const [contacts, setContacts] = useState<Contact[]>([]);
  const [setupDone, setSetupDone] = useState(false);

  const refreshData = useCallback(() => {
    setProfileState(getProfile());
    setTransactions(getTransactions());
    setContacts(getContacts());
    setSetupDone(isSetup());
  }, []);

  useEffect(() => {
    refreshData();
  }, [refreshData]);

  const setupAccount = (name: string, phone: string) => {
    const p = createDefaultProfile(name, phone);
    saveProfile(p);
    markSetup();
    refreshData();
  };

  const sendMoney = (to: Contact, amount: number, pin: string, note: string) => {
    if (!profile) return { success: false, message: "Account not set up" };
    if (pin !== profile.pin) return { success: false, message: "Incorrect UPI PIN" };
    if (amount <= 0) return { success: false, message: "Invalid amount" };
    if (amount > profile.balance) return { success: false, message: "Insufficient balance" };

    const updated = { ...profile, balance: profile.balance - amount };
    saveProfile(updated);

    const tx: Transaction = {
      id: generateTxId(),
      type: "send",
      amount,
      from: profile.upiId,
      to: to.upiId,
      timestamp: Date.now(),
      note: note || `Payment to ${to.name}`,
      status: "success",
    };
    saveTransaction(tx);
    saveContact(to);
    refreshData();
    return { success: true, message: `Sent Rs.${amount} to ${to.name}` };
  };

  const deposit = (amount: number, pin: string) => {
    if (!profile) return { success: false, message: "Account not set up" };
    if (pin !== profile.pin) return { success: false, message: "Incorrect UPI PIN" };
    if (amount <= 0) return { success: false, message: "Invalid amount" };

    const updated = { ...profile, balance: profile.balance + amount };
    saveProfile(updated);

    const tx: Transaction = {
      id: generateTxId(),
      type: "deposit",
      amount,
      from: "Bank Account",
      to: profile.upiId,
      timestamp: Date.now(),
      note: "Cash deposit",
      status: "success",
    };
    saveTransaction(tx);
    refreshData();
    return { success: true, message: `Deposited Rs.${amount} successfully` };
  };

  const withdraw = (amount: number, pin: string) => {
    if (!profile) return { success: false, message: "Account not set up" };
    if (pin !== profile.pin) return { success: false, message: "Incorrect UPI PIN" };
    if (amount <= 0) return { success: false, message: "Invalid amount" };
    if (amount > profile.balance) return { success: false, message: "Insufficient balance" };

    const updated = { ...profile, balance: profile.balance - amount };
    saveProfile(updated);

    const tx: Transaction = {
      id: generateTxId(),
      type: "withdraw",
      amount,
      from: profile.upiId,
      to: "Bank Account",
      timestamp: Date.now(),
      note: "Cash withdrawal",
      status: "success",
    };
    saveTransaction(tx);
    refreshData();
    return { success: true, message: `Withdrawn Rs.${amount} successfully` };
  };

  const changePin = (oldPin: string, newPin: string) => {
    if (!profile) return { success: false, message: "Account not set up" };
    if (oldPin !== profile.pin) return { success: false, message: "Incorrect current PIN" };
    if (newPin.length !== 4) return { success: false, message: "PIN must be 4 digits" };

    const updated = { ...profile, pin: newPin };
    saveProfile(updated);
    refreshData();
    return { success: true, message: "PIN changed successfully" };
  };

  return (
    <UpiContext.Provider
      value={{
        profile,
        transactions,
        contacts,
        setupDone,
        setupAccount,
        sendMoney,
        deposit,
        withdraw,
        changePin,
        refreshData,
      }}
    >
      {children}
    </UpiContext.Provider>
  );
}
Updated todos
Now let me build all the pages. I'll create the main app page with all the screens in a single-page app flow.

page.tsx
+1054
"use client";

import React, { useState, useEffect } from "react";
import { UpiProvider, useUpi } from "@/lib/upi-context";
import { Contact } from "@/lib/storage";

// ===== SETUP SCREEN =====
function SetupScreen() {
  const { setupAccount } = useUpi();
  const [name, setName] = useState("");
  const [phone, setPhone] = useState("");

  const handleSetup = () => {
    if (name.trim().length < 2) return;
    if (phone.trim().length !== 10) return;
    setupAccount(name.trim(), phone.trim());
  };

  return (
    <div className="flex min-h-screen flex-col items-center justify-center bg-gradient-to-br from-violet-600 to-indigo-700 px-4">
      <div className="w-full max-w-sm rounded-3xl bg-white p-8 shadow-2xl">
        <div className="mb-6 text-center">
          <div className="mx-auto mb-3 flex h-16 w-16 items-center justify-center rounded-2xl bg-violet-100">
            <span className="text-3xl font-bold text-violet-600">U</span>
          </div>
          <h1 className="text-2xl font-bold text-gray-900">UPI Offline Pay</h1>
          <p className="mt-1 text-sm text-gray-500">Network-based transactions via *99#</p>
        </div>

        <div className="space-y-4">
          <div>
            <label className="mb-1 block text-xs font-semibold text-gray-600 uppercase">Full Name</label>
            <input
              type="text"
              value={name}
              onChange={(e) => setName(e.target.value)}
              placeholder="Enter your name"
              className="w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 text-sm outline-none transition focus:border-violet-400 focus:ring-2 focus:ring-violet-100"
            />
          </div>
          <div>
            <label className="mb-1 block text-xs font-semibold text-gray-600 uppercase">Phone Number</label>
            <input
              type="tel"
              value={phone}
              onChange={(e) => setPhone(e.target.value.replace(/\D/g, "").slice(0, 10))}
              placeholder="10-digit mobile number"
              className="w-full rounded-xl border border-gray-200 bg-gray-50 px-4 py-3 text-sm outline-none transition focus:border-violet-400 focus:ring-2 focus:ring-violet-100"
            />
          </div>
          <button
            onClick={handleSetup}
            disabled={name.trim().length < 2 || phone.trim().length !== 10}
            className="w-full rounded-xl bg-violet-600 py-3.5 text-sm font-bold text-white transition hover:bg-violet-700 disabled:opacity-40"
          >
            Create Account
          </button>
          <p className="text-center text-xs text-gray-400">Default PIN: 1234 | Starting balance: Rs.25,000</p>
        </div>
      </div>
    </div>
  );
}

// ===== HOME SCREEN =====
function HomeScreen({ onNavigate }: { onNavigate: (screen: string) => void }) {
  const { profile, transactions } = useUpi();
  const [showBalance, setShowBalance] = useState(false);

  if (!profile) return null;

  const recentTxs = transactions.slice(0, 3);

  const quickActions = [
    { label: "Send Money", icon: "arrow-up-right", screen: "send", color: "bg-blue-500" },
    { label: "Deposit", icon: "arrow-down", screen: "deposit", color: "bg-green-500" },
    { label: "Withdraw", icon: "arrow-up", screen: "withdraw", color: "bg-orange-500" },
    { label: "USSD *99#", icon: "hash", screen: "ussd", color: "bg-violet-500" },
    { label: "History", icon: "clock", screen: "history", color: "bg-cyan-500" },
    { label: "Profile", icon: "user", screen: "profile", color: "bg-pink-500" },
  ];

  return (
    <div className="flex min-h-screen flex-col bg-gray-50">
      {/* Header */}
      <div className="bg-gradient-to-r from-violet-600 to-indigo-600 px-5 pb-8 pt-6">
        <div className="flex items-center justify-between">
          <div>
            <p className="text-sm text-violet-200">Welcome back,</p>
            <h2 className="text-xl font-bold text-white">{profile.name}</h2>
          </div>
          <button
            onClick={() => onNavigate("profile")}
            className="flex h-10 w-10 items-center justify-center rounded-full bg-white/20 text-white"
          >
            <svg className="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
            </svg>
          </button>
        </div>

        {/* Balance Card */}
        <div className="mt-5 rounded-2xl bg-white/10 backdrop-blur-sm p-5">
          <div className="flex items-center justify-between">
            <div>
              <p className="text-xs font-medium text-violet-200 uppercase">Available Balance</p>
              <p className="mt-1 text-3xl font-bold text-white">
                {showBalance ? `Rs.${profile.balance.toLocaleString("en-IN")}` : "Rs.****"}
              </p>
            </div>
            <button
              onClick={() => setShowBalance(!showBalance)}
              className="rounded-xl bg-white/20 px-4 py-2 text-xs font-semibold text-white"
            >
              {showBalance ? "Hide" : "Show"}
            </button>
          </div>
          <p className="mt-2 text-xs text-violet-200">UPI ID: {profile.upiId}</p>
        </div>
      </div>

      {/* Quick Actions */}
      <div className="px-5 -mt-4">
        <div className="rounded-2xl bg-white p-4 shadow-lg shadow-gray-200/50">
          <div className="grid grid-cols-3 gap-3">
            {quickActions.map((action) => (
              <button
                key={action.screen}
                onClick={() => onNavigate(action.screen)}
                className="flex flex-col items-center gap-2 rounded-xl p-3 transition hover:bg-gray-50 active:scale-95"
              >
                <div className={`flex h-12 w-12 items-center justify-center rounded-xl ${action.color} text-white`}>
                  <ActionIcon name={action.icon} />
                </div>
                <span className="text-xs font-medium text-gray-700">{action.label}</span>
              </button>
            ))}
          </div>
        </div>
      </div>

      {/* USSD Banner */}
      <div className="px-5 mt-4">
        <button
          onClick={() => onNavigate("ussd")}
          className="w-full rounded-2xl bg-gradient-to-r from-amber-400 to-orange-500 p-4 text-left shadow-lg shadow-orange-200/50 transition active:scale-[0.98]"
        >
          <p className="text-sm font-bold text-white">Dial *99# for Offline Banking</p>
          <p className="mt-0.5 text-xs text-white/80">Use USSD codes to transact without internet</p>
        </button>
      </div>

      {/* Recent Transactions */}
      <div className="mt-5 flex-1 px-5 pb-6">
        <div className="flex items-center justify-between">
          <h3 className="text-sm font-bold text-gray-900">Recent Transactions</h3>
          {transactions.length > 0 && (
            <button onClick={() => onNavigate("history")} className="text-xs font-semibold text-violet-600">
              View All
            </button>
          )}
        </div>
        <div className="mt-3 space-y-2">
          {recentTxs.length === 0 ? (
            <div className="rounded-xl bg-white p-6 text-center">
              <p className="text-sm text-gray-400">No transactions yet</p>
            </div>
          ) : (
            recentTxs.map((tx) => (
              <div key={tx.id} className="flex items-center gap-3 rounded-xl bg-white p-3 shadow-sm">
                <div
                  className={`flex h-10 w-10 shrink-0 items-center justify-center rounded-full ${
                    tx.type === "send" || tx.type === "withdraw"
                      ? "bg-red-100 text-red-600"
                      : "bg-green-100 text-green-600"
                  }`}
                >
                  {tx.type === "send" || tx.type === "withdraw" ? (
                    <svg className="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M7 11l5-5m0 0l5 5m-5-5v12" />
                    </svg>
                  ) : (
                    <svg className="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M17 13l-5 5m0 0l-5-5m5 5V6" />
                    </svg>
                  )}
                </div>
                <div className="flex-1 min-w-0">
                  <p className="text-sm font-medium text-gray-900 truncate">{tx.note}</p>
                  <p className="text-xs text-gray-400">{new Date(tx.timestamp).toLocaleString()}</p>
                </div>
                <p
                  className={`text-sm font-bold ${
                    tx.type === "send" || tx.type === "withdraw" ? "text-red-600" : "text-green-600"
                  }`}
                >
                  {tx.type === "send" || tx.type === "withdraw" ? "-" : "+"}Rs.{tx.amount.toLocaleString("en-IN")}
                </p>
              </div>
            ))
          )}
        </div>
      </div>
    </div>
  );
}

// ===== SEND MONEY SCREEN =====
function SendMoneyScreen({ onNavigate }: { onNavigate: (screen: string) => void }) {
  const { contacts, sendMoney, profile } = useUpi();
  const [step, setStep] = useState<"select" | "amount" | "pin" | "result">("select");
  const [selectedContact, setSelectedContact] = useState<Contact | null>(null);
  const [amount, setAmount] = useState("");
  const [pin, setPin] = useState("");
  const [note, setNote] = useState("");
  const [result, setResult] = useState<{ success: boolean; message: string } | null>(null);
  const [search, setSearch] = useState("");

  const filteredContacts = contacts.filter(
    (c) => c.name.toLowerCase().includes(search.toLowerCase()) || c.phone.includes(search)
  );

  const handleSend = () => {
    if (!selectedContact) return;
    const res = sendMoney(selectedContact, parseFloat(amount), pin, note);
    setResult(res);
    setStep("result");
  };

  return (
    <div className="flex min-h-screen flex-col bg-gray-50">
      <Header title="Send Money" onBack={() => (step === "select" ? onNavigate("home") : setStep("select"))} />

      {step === "select" && (
        <div className="flex-1 px-5 pt-4 pb-6">
          <input
            type="text"
            value={search}
            onChange={(e) => setSearch(e.target.value)}
            placeholder="Search name or phone number"
            className="w-full rounded-xl border border-gray-200 bg-white px-4 py-3 text-sm outline-none focus:border-violet-400"
          />
          <div className="mt-4 space-y-2">
            {filteredContacts.map((contact) => (
              <button
                key={contact.phone}
                onClick={() => {
                  setSelectedContact(contact);
                  setStep("amount");
                }}
                className="flex w-full items-center gap-3 rounded-xl bg-white p-3 text-left transition hover:bg-gray-50 shadow-sm"
              >
                <div className="flex h-10 w-10 items-center justify-center rounded-full bg-violet-100 text-sm font-bold text-violet-600">
                  {contact.name[0]}
                </div>
                <div>
                  <p className="text-sm font-medium text-gray-900">{contact.name}</p>


import ErrorReporter from "@/components/ErrorReporter";
import Script from "next/script";

export const metadata: Metadata = {
  title: "Create Next App",
  description: "Generated by create next app",
  title: "UPI Offline Pay - *99# Banking",
  description: "Offline UPI transactions using USSD network codes like *99#",
};

export default function RootLayout({
  children,

