# dziedziczenie_kompozycje_wyj-tki
dziedziczenie_kompozyjce_wyjątki

import sys
import json
import csv
import pickle
from abc import ABC, abstractmethod
from pathlib import Path

class FileHandler(ABC):

    def __init__(self, filename):
        self.filename = filename

    @abstractmethod
    def read(self):
        pass

    @abstractmethod
    def write(self, data):
        pass

class CSVHandler(FileHandler):
    def read(self):
        with open(self.filename, newline='', encoding='utf-8') as f:
            return [row for row in csv.reader(f)]

    def write(self, data):
        with open(self.filename, 'w', newline='', encoding='utf-8') as f:
            writer = csv.writer(f)
            writer.writerows(data)

class JSONHandler(FileHandler):
    def read(self):
        with open(self.filename, encoding='utf-8') as f:
            return json.load(f)

    def write(self, data):
        with open(self.filename, 'w', encoding='utf-8') as f:
            json.dump(data, f, indent=4, ensure_ascii=False)

class TXTHandler(FileHandler):
    def read(self):
        with open(self.filename, encoding='utf-8') as f:
            return [line.strip().split(',') for line in f.readlines()]

    def write(self, data):
        with open(self.filename, 'w', encoding='utf-8') as f:
            for row in data:
                f.write(','.join(map(str, row)) + '\n')

class PickleHandler(FileHandler):
    def read(self):
        with open(self.filename, 'rb') as f:
            return pickle.load(f)

    def write(self, data):
        with open(self.filename, 'wb') as f:
            pickle.dump(data, f)

def get_handler(filename, mode='read'):
    ext = Path(filename).suffix.lower()
    handlers = {
        '.csv': CSVHandler,
        '.json': JSONHandler,
        '.txt': TXTHandler,
        '.pickle': PickleHandler
    }

    if ext not in handlers:
        raise ValueError(f"Nieobsługiwany format pliku: {ext}")

    return handlers[ext](filename)

def apply_changes(data, changes):
    for change in changes:
        try:
            x, y, value = change.split(',', 2)
            x, y = int(x), int(y)
            data[y][x] = value
        except Exception as e:
            print(f"Błąd przy zmianie '{change}': {e}")
    return data

def main():
    if len(sys.argv) < 3:
        print("Użycie: python reader.py <plik_wejsciowy> <plik_wyjsciowy> <zmiana_1> <zmiana_2> ...")
        sys.exit(1)

    input_file = sys.argv[1]
    output_file = sys.argv[2]
    changes = sys.argv[3:]

    reader = get_handler(input_file)
    data = reader.read()

    data = apply_changes(data, changes)

    print("\nZmienione dane:")
    for row in data:
        print(','.join(map(str, row)))

    writer = get_handler(output_file)
    writer.write(data)
    print(f"\n✅ Dane zapisano do pliku: {output_file}")

####################################
dane do pliku in.json:

[
    ["gitara", "3", "7", "2"],
    ["kanapka", "12", "5", "kubek"],
    ["pedzel", "9", "34", "5"],
    ["plakat", "czerwony", "8", "6"]
]

###################################
dane out.csv: 
gitara,3,7,2
kanapka,12,5,kubek
pedzel,17,34,5
plakat,czerwony,8,0

if __name__ == "__main__":
    main()
