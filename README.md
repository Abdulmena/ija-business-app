from pathlib import Path
from zipfile import ZipFile

# Create a simple React app folder structure with the previously generated code
base_path = Path("/mnt/data/ija-business-app")
src_path = base_path / "src"
components_path = src_path / "components" / "ui"
components_path.mkdir(parents=True, exist_ok=True)

# Save the main app file
app_code = '''// IJA Import & Export Business App - Starter Code
// Frontend: React with TailwindCSS UI
// Backend and Database will be added separately

import React from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from "@/components/ui/table";

const shipments = [
  {
    orderId: "IJA001/24",
    blNumber: "JIB500015100",
    carrier: "PIL",
    etd: "2025-02-12",
    eta: "2025-02-25",
    duration: "13 Days",
    status: "Delivered",
  },
  {
    orderId: "IJA002/24",
    blNumber: "JIB500015101",
    carrier: "MAERSK",
    etd: "2025-03-01",
    eta: "2025-03-18",
    duration: "17 Days",
    status: "In Transit",
  },
];

export default function App() {
  return (
    <div className="min-h-screen bg-gray-50 p-6">
      <h1 className="text-2xl font-bold mb-4">📦 IJA Import & Export – Business Dashboard</h1>

      <Tabs defaultValue="shipments" className="w-full">
        <TabsList className="mb-6">
          <TabsTrigger value="shipments">Shipment Tracker</TabsTrigger>
          <TabsTrigger value="stock">Stock</TabsTrigger>
          <TabsTrigger value="invoices">Invoices</TabsTrigger>
          <TabsTrigger value="documents">Documents</TabsTrigger>
        </TabsList>

        {/* Shipment Tracker */}
        <TabsContent value="shipments">
          <Card>
            <CardContent className="p-4">
              <Table>
                <TableHeader>
                  <TableRow>
                    <TableHead>Order ID</TableHead>
                    <TableHead>BL Number</TableHead>
                    <TableHead>Carrier</TableHead>
                    <TableHead>ETD</TableHead>
                    <TableHead>ETA</TableHead>
                    <TableHead>Duration</TableHead>
                    <TableHead>Status</TableHead>
                  </TableRow>
                </TableHeader>
                <TableBody>
                  {shipments.map((s, idx) => (
                    <TableRow key={idx}>
                      <TableCell>{s.orderId}</TableCell>
                      <TableCell>{s.blNumber}</TableCell>
                      <TableCell>{s.carrier}</TableCell>
                      <TableCell>{s.etd}</TableCell>
                      <TableCell>{s.eta}</TableCell>
                      <TableCell>{s.duration}</TableCell>
                      <TableCell>
                        <Badge variant={s.status === "Delivered" ? "success" : "secondary"}>{s.status}</Badge>
                      </TableCell>
                    </TableRow>
                  ))}
                </TableBody>
              </Table>
            </CardContent>
          </Card>
        </TabsContent>

        {/* Placeholder Tabs */}
        <TabsContent value="stock">
          <Card><CardContent className="p-4 text-gray-500">Stock module coming soon…</CardContent></Card>
        </TabsContent>
        <TabsContent value="invoices">
          <Card><CardContent className="p-4 text-gray-500">Invoice module coming soon…</CardContent></Card>
        </TabsContent>
        <TabsContent value="documents">
          <Card><CardContent className="p-4 text-gray-500">Document module coming soon…</CardContent></Card>
        </TabsContent>
      </Tabs>
    </div>
  );
}
'''
(src_path / "App.jsx").write_text(app_code)

# Create a basic package.json
package_json = '''
{
  "name": "ija-business-app",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-scripts": "5.0.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
}
'''
(base_path / "package.json").write_text(package_json)

# Zip the directory
zip_path = "/mnt/data/ija-business-app.zip"
with ZipFile(zip_path, "w") as zipf:
    for file_path in base_path.rglob("*"):
        zipf.write(file_path, file_path.relative_to(base_path.parent))

zip_path
