Welcome to the SpringFundamental wiki!

Wiring by reference:

    <beans>
	<bean name="employeeRepository" class="com.bhajan.repository.EmployeeRepositoryStubImpl"/>
	<bean name="employeeService" class="com.bhajan.service.EmployeeServiceImpl">
		<property name="employeeRepository" ref="employeeRepository"/>
	</bean>
    </beans>

Wiring by constructor:

    <beans>
	<bean name="employeeRepository" class="com.bhajan.repository.EmployeeRepositoryStubImpl"/>
	<bean name="employeeService" class="com.bhajan.service.EmployeeServiceImpl">
		<constructor-arg index="0" ref="employeeRepository"/>
	</bean>
    </beans>


