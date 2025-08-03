# parcingergashev-
парковка штрафной
// Veb-ilova: Shtraf-stoyanka (Supabase bilan, PDF, Filtrlar)
import { useState, useEffect } from "react";
import { createClient } from "@supabase/supabase-js";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import jsPDF from "jspdf";

const supabaseUrl = "https://ohneusmdmhgslqrvtlrk.supabase.co";
const supabaseKey = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im9obmV1c21kbWhnc2xxcnZ0bHJrIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTQyMzI2NzMsImV4cCI6MjA2OTgwODY3M30.xYX2bafCOCfKhWbxltvVp247S8_8BXm3bOv-0N06FHQ";
const supabase = createClient(supabaseUrl, supabaseKey);

export default function App() {
  const [user, setUser] = useState(null);
  const [loginData, setLoginData] = useState({ username: "", password: "" });
  const [cars, setCars] = useState([]);
  const [plate, setPlate] = useState("");
  const [filterPlate, setFilterPlate] = useState("");
  const [filterDate, setFilterDate] = useState("");

  useEffect(() => {
    fetchCars();
  }, []);

  const fetchCars = async () => {
    const { data, error } = await supabase.from("cars").select("*").order("entry", { ascending: false });
    if (!error) setCars(data);
  };

  const handleLogin = () => {
    if (loginData.username === "admin" && loginData.password === "1234") {
      setUser("admin");
    } else {
      alert("Login yoki parol noto‘g‘ri");
    }
  };

  const handleEntry = async () => {
    const { error } = await supabase.from("cars").insert({ plate, entry: new Date().toISOString(), exit: null });
    if (!error) fetchCars();
    setPlate("");
  };

  const handleExit = async (id) => {
    await supabase.from("cars").update({ exit: new Date().toISOString() }).eq("id", id);
    fetchCars();
  };

  const exportPDF = () => {
    const doc = new jsPDF();
    doc.setFontSize(14);
    doc.text("Mashinalar ro'yxati", 20, 20);
    let y = 30;
    filteredCars.forEach((car, idx) => {
      doc.text(`${idx + 1}. ${car.plate} | Kirish: ${car.entry} | Chiqish: ${car.exit || "yo'q"}`, 20, y);
      y += 10;
    });
    doc.save("mashinalar.pdf");
  };

  const today = new Date().toISOString().split("T")[0];

  const stats = {
    total: cars.filter((c) => c.exit === null).length,
    enteredToday: cars.filter((c) => c.entry?.startsWith(today)).length,
    exitedToday: cars.filter((c) => c.exit?.startsWith(today)).length,
  };

  const filteredCars = cars.filter((car) => {
    const matchPlate = filterPlate === "" || car.plate.includes(filterPlate);
    const matchDate = filterDate === "" || car.entry?.startsWith(filterDate);
    return matchPlate && matchDate;
  });

  if (!user) {
    return (
      <div className="flex flex-col items-center justify-center h-screen">
        <Card className="w-80 p-4">
          <CardContent className="flex flex-col gap-2">
            <h2 className="text-xl font-bold">Tizimga kirish</h2>
            <Input
              placeholder="Login"
              value={loginData.username}
              onChange={(e) => setLoginData({ ...loginData, username: e.target.value })}
            />
            <Input
              type="password"
              placeholder="Parol"
              value={loginData.password}
              onChange={(e) => setLoginData({ ...loginData, password: e.target.value })}
            />
            <Button onClick={handleLogin}>Kirish</Button>
          </CardContent>
        </Card>
      </div>
    );
  }

  return (
    <div className="p-6 space-y-4">
      <h1 className="text-2xl font-bold">Shtraf-stoyanka boshqaruvi</h1>

      <Card className="p-4">
        <CardContent className="space-y-2">
          <p>Bugun kirgan mashinalar: {stats.enteredToday}</p>
          <p>Bugun chiqqan mashinalar: {stats.exitedToday}</p>
          <p>Hozirgi mashinalar soni: {stats.total}</p>
        </CardContent>
      </Card>

      <div className="flex gap-2 items-center">
        <Input
          placeholder="Avtomobil raqami"
          value={plate}
          onChange={(e) => setPlate(e.target.value)}
        />
        <Button onClick={handleEntry}>Kiritish</Button>
        <Button variant="outline" onClick={exportPDF}>PDF yuklab olish</Button>
      </div>

      <div className="flex gap-2">
        <Input
          placeholder="Filtr: raqam"
          value={filterPlate}
          onChange={(e) => setFilterPlate(e.target.value)}
        />
        <Input
          type="date"
          value={filterDate}
          onChange={(e) => setFilterDate(e.target.value)}
        />
      </div>

      <h2 className="text-lg font-semibold">Mashinalar ro'yxati</h2>
      <ul className="space-y-1">
        {filteredCars.map((car) => (
          <li key={car.id} className="flex justify-between items-center border p-2 rounded">
            <span>{car.plate}</span>
            <span>
              {car.exit ? "Chiqqan" : <Button onClick={() => handleExit(car.id)}>Chiqarish</Button>}
            </span>
          </li>
        ))}
      </ul>
    </div>
  );
}
