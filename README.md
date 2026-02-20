Coal-Fired Power Plant Profit Optimisation Model
MSc Business Analytics – Mathematical Modelling
University of Manchester

1. Project Overview
This project develops a linear programming (LP) optimisation model to determine the
optimal fuel-burning schedule for a UK coal-fired power plant over a five-month period
(June–October).
The objective was to maximise profit while complying with environmental, operational, and
regulatory constraints.

2. Business Context
The power plant operates under:
• SO₂ emission limits
• CO₂ trading costs
• Renewable Obligation Certificate (ROC) incentives
• Fuel availability constraints
• Time-of-day electricity pricing
Management must decide how much of each fuel type to burn in different months and
pricing periods to maximise profitability while remaining compliant.

3. Objective Function
The model maximises total profit:
Total Profit =
(Electricity Revenue + Renewable Incentives)
− Fuel Costs
− Transmission Costs
− CO₂ Emission Costs

4. Model Structure
Decision Variables:
Tonnes of each fuel type burned across 5 months, 4 pricing periods, and 5 fuel types.
Constraints:
• SO₂ emission limit
• CO₂ trading cost structure
• Plant capacity limits
• Fuel supply availability
• Operational feasibility constraints

5. Methodology
• Linear Programming (LP) formulation
• Implemented in Microsoft Excel
• Solved using Excel Solver (Simplex LP method)
• Sensitivity analysis conducted using Solver reports

6. Key Results
• Maximum achievable profit: £22.41 million
• Total energy generation: 2,688,000 MWh
• SO₂ constraint binding at 9,000 tonnes
• Stockpile fuel contributed 37% of total profit
• Biomass contributed 32% of profit due to renewable incentives

7. Sensitivity Analysis
Constraint Sensitivity:
• Shadow price of SO₂: £359.6 per tonne
• Increasing plant capacity improves profit by 18.7%
Parameter Sensitivity:
• Doubling CO₂ trading prices reduces profit by 85.9%
• Model highly sensitive to carbon pricing fluctuations

8. Scenario Analysis – FGD Investment
Simulated installation of Flue Gas Desulfurisation (FGD) system:
• 90% SO₂ removal efficiency
• 82.33% reduction in emissions
• 7.1% increase in energy generation
• 5.1% decrease in profit due to operating costs
Demonstrates trade-off between environmental compliance and profitability.

9. Business Implications
• Profitability strongly constrained by environmental policy
• Carbon price volatility represents significant financial risk
• LP model enables data-driven operational decision-making
• Re-optimisation recommended under policy or market changes

10. Tools Used
• Microsoft Excel
• Excel Solver (Simplex LP)
• Sensitivity Report Analysis

11. Files Included
• Excel optimisation model
• Solver configuration
• Sensitivity analysis output
