DA is an Edge Delivery project itself. It uses the same `aem up` conventions as other projects. There are some differences in developer experience that are notable.

1. DA uses Nx (Next-gen shell) for certain functionality: a common UI, blocks that are of value outside the scope of DA, etc. - 
 https://github.com/adobe/da-nx
    1. If you develop a feature in Nexter, you can use `https://localhost:3000/?nx=local` which means: "Use my local DA instance in combination with my local Nx instance." Note: DA will live refresh, but because of the query param, any changes in nexter will require a manual refresh. Mitigation: develop directly in Nx.