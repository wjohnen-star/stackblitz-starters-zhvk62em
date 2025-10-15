/pages/index.js
app/page.tsx
import { useState } from "react";
import { Plus, Trash } from "lucide-react";

export default function ChecklistApp() {
  const [lists, setLists] = useState([{ title: "Segeln", items: [] }]);
  const [newListName, setNewListName] = useState("");

  const addList = () => {
    if (!newListName.trim()) return;
    setLists([...lists, { title: newListName, items: [] }]);
    setNewListName("");
  };

  const addItem = (index, text) => {
    if (!text.trim()) return;
    const updated = [...lists];
    updated[index].items.push({ text, done: false });
    setLists(updated);
  };

  const toggleItem = (listIndex, itemIndex) => {
    const updated = [...lists];
    updated[listIndex].items[itemIndex].done =
      !updated[listIndex].items[itemIndex].done;
    setLists(updated);
  };

  const deleteItem = (listIndex, itemIndex) => {
    const updated = [...lists];
    updated[listIndex].items.splice(itemIndex, 1);
    setLists(updated);
  };

  return (
    <div className="p-6 grid gap-6 max-w-3xl mx-auto font-sans">
      <h1 className="text-3xl font-bold text-center mb-4">
        📝 Checklisten-App
      </h1>

      <div className="flex gap-2 justify-center mb-4">
        <input
          type="text"
          placeholder="Neue Checkliste..."
          value={newListName}
          onChange={(e) => setNewListName(e.target.value)}
          className="border rounded-lg px-3 py-2 w-1/2"
        />
        <button
          onClick={addList}
          className="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 flex items-center gap-1"
        >
          <Plus className="w-4 h-4" /> Hinzufügen
        </button>
      </div>

      {lists.map((list, i) => (
        <div key={i} className="border rounded-xl shadow-sm p-4">
          <h2 className="text-xl font-semibold mb-3">{list.title}</h2>
          <Checklist
            list={list}
            onToggle={(j) => toggleItem(i, j)}
            onDelete={(j) => deleteItem(i, j)}
            onAdd={(t) => addItem(i, t)}
          />
        </div>
      ))}
    </div>
  );
}

function Checklist({ list, onToggle, onDelete, onAdd }) {
  const [newItem, setNewItem] = useState("");

  const allDone =
    list.items.length > 0 && list.items.every((item) => item.done);

  return (
    <div className="space-y-2">
      {list.items.map((item, j) => (
        <div
          key={j}
          className="flex items-center justify-between border rounded-lg p-2"
        >
          <div className="flex items-center gap-2">
            <input
              type="checkbox"
              checked={item.done}
              onChange={() => onToggle(j)}
              className="w-4 h-4 accent-green-600"
            />
            <span
              className={`${
                item.done
                  ? "text-green-600 line-through font-semibold"
                  : "text-gray-700"
              }`}
            >
              {item.text}
            </span>
          </div>
          <button
            onClick={() => onDelete(j)}
            className="text-red-500 hover:text-red-700"
          >
            <Trash className="w-4 h-4" />
          </button>
        </div>
      ))}

      <div className="flex gap-2 mt-2">
        <input
          type="text"
          placeholder="Neuer Punkt..."
          value={newItem}
          onChange={(e) => setNewItem(e.target.value)}
          className="border rounded-lg px-3 py-2 flex-1"
        />
        <button
          onClick={() => {
            onAdd(newItem);
            setNewItem("");
          }}
          className="bg-blue-600 text-white px-3 py-2 rounded-lg hover:bg-blue-700 flex items-center gap-1"
        >
          <Plus className="w-4 h-4" />
        </button>
      </div>

      {allDone && (
        <div className="text-green-600 font-semibold text-center mt-3">
          ✅ Checklist complete
        </div>
      )}
    </div>
  );
}
