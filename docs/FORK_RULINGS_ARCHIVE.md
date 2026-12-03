# Archive rulings of the Silvarbor fork

- archive-loose-objects-bounded: After each archive commit batch, when the archive's loose Git objects pass 10,000, the server packs them and removes the packed loose originals in the same pass; the archive keeps its `YYYY/MM/` directory layout.
