# Distributed System Designs

My system design notes for interview practice. Each design is written the way I would walk through it in an interview: gather information, agree on requirements, draw the block diagram, explain the details, and finish with questions and answers.

## Designs

- [Distributed Cache](designs/distributed-cache/distributed-cache-design.md)
- [Blob Storage](designs/blob-storage/blob-storage-design.md)

## Structure

```text
.
├── designs/
│   └── <system-name>/
│       ├── README.md    # the full write-up
│       └── diagrams/    # images and diagram source files
└── template/            # starting point for every new design
```

## Adding a Design

1. Copy the template: `cp -R template designs/<system-name>`
2. Set the title in the new `README.md`.
3. Add it to the list of designs above.
